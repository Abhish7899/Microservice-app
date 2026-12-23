// =============================================================================
// Stage 3 Declarative Jenkins Pipeline: ArgoCD GitOps CI/CD to AWS Kubernetes
// =============================================================================
// Key Architectural Highlights:
// 1. [skip ci] loop prevention for automated GitOps tag-update commits
// 2. Immutable ECR Image Tagging (sha-${GIT_COMMIT[0..6]})
// 3. Parallel Multi-Service Docker Build & Idempotent ECR Push
// 4. AWS IAM Instance Profile Authentication (Zero static access keys)
// 5. Dynamic Infrastructure Discovery via AWS SSM Parameter Store
// 6. AWS Secrets Manager -> Kubernetes Secret sync via SSM (masked in logs)
// 7. GitOps Pull Model: Updates k8s/kustomization.yaml & pushes to main;
//    ArgoCD reconciles the prod namespace automatically
// 8. Retry-based ALB smoke tests accounting for ArgoCD ~3-min poll interval
// =============================================================================

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
    }

    parameters {
        booleanParam(name: 'FORCE_BUILD', defaultValue: false, description: 'Bypass [skip ci] check (use when rebuilding on a fresh cluster)')
    }

    environment {
        AWS_DEFAULT_REGION   = 'ap-southeast-2'
        AWS_REGION           = 'ap-southeast-2'
        K8S_NAMESPACE        = 'prod'
        IMAGE_TAG            = "sha-${env.GIT_COMMIT ? env.GIT_COMMIT.take(7) : 'manual'}"
        PROJECT_TAG          = 'task-stats-microservices'
    }

    stages {
        // ---------------------------------------------------------------------
        // Stage 1: Loop Prevention, Discovery & Dynamic Parameter Resolution
        // ---------------------------------------------------------------------
        stage('Init & Fetch AWS Metadata') {
            steps {
                script {
                    def lastCommitMsg = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()

                    if (lastCommitMsg.contains('[skip ci]') && !params.FORCE_BUILD) {
                        env.SKIP_BUILD = 'true'
                        echo "[INFO] Commit message contains [skip ci] and FORCE_BUILD is false. Skipping build, secret sync, GitOps push, and smoke test stages."
                        return
                    }

                    if (lastCommitMsg.contains('[skip ci]') && params.FORCE_BUILD) {
                        echo "[INFO] FORCE_BUILD=true: bypassing [skip ci] check for fresh cluster rebuild."
                    }

                    env.SKIP_BUILD = 'false'

                    echo "=========================================================="
                    echo " Stage 1: Resolving Infrastructure Metadata via AWS SSM   "
                    echo " Target Region : ${AWS_REGION}                            "
                    echo " Target Image  : ${IMAGE_TAG}                             "
                    echo "=========================================================="

                    // Resolve ECR Repository URLs from SSM Parameter Store (Stage 1 Output)
                    env.TASK_ECR_URL = sh(
                        script: "aws ssm get-parameter --name /prod/app/ecr_task_repo_url --query 'Parameter.Value' --output text --region ${AWS_REGION}",
                        returnStdout: true
                    ).trim()

                    env.STATS_ECR_URL = sh(
                        script: "aws ssm get-parameter --name /prod/app/ecr_stats_repo_url --query 'Parameter.Value' --output text --region ${AWS_REGION}",
                        returnStdout: true
                    ).trim()

                    env.FRONTEND_ECR_URL = sh(
                        script: "aws ssm get-parameter --name /prod/app/ecr_frontend_repo_url --query 'Parameter.Value' --output text --region ${AWS_REGION}",
                        returnStdout: true
                    ).trim()

                    // Resolve RDS PostgreSQL Endpoint from SSM
                    env.RDS_ENDPOINT = sh(
                        script: "aws ssm get-parameter --name /prod/app/rds_endpoint --query 'Parameter.Value' --output text --region ${AWS_REGION}",
                        returnStdout: true
                    ).trim()

                    // Resolve Public ALB DNS Name from SSM
                    env.ALB_DNS = sh(
                        script: "aws ssm get-parameter --name /prod/app/alb_dns --query 'Parameter.Value' --output text --region ${AWS_REGION}",
                        returnStdout: true
                    ).trim()

                    // Identify Kubernetes Master Node EC2 Instance ID for SSM Secret Sync
                    env.MASTER_INSTANCE_ID = sh(
                        script: """
                            aws ec2 describe-instances \
                                --filters "Name=tag:Project,Values=${PROJECT_TAG}" \
                                          "Name=tag:Role,Values=k8s-master" \
                                          "Name=instance-state-name,Values=running" \
                                --query "Reservations[0].Instances[0].InstanceId" \
                                --output text \
                                --region ${AWS_REGION}
                        """,
                        returnStdout: true
                    ).trim()

                    // Extract ECR Registry Host from Repository URL
                    env.ECR_REGISTRY = env.TASK_ECR_URL.tokenize('/')[0]

                    echo "Discovered Metadata:"
                    echo " - task-service ECR    : ${env.TASK_ECR_URL}"
                    echo " - stats-service ECR   : ${env.STATS_ECR_URL}"
                    echo " - frontend-service ECR: ${env.FRONTEND_ECR_URL}"
                    echo " - ECR Registry Host   : ${env.ECR_REGISTRY}"
                    echo " - RDS Endpoint        : ${env.RDS_ENDPOINT}"
                    echo " - ALB Public DNS      : ${env.ALB_DNS}"
                    echo " - Master EC2 ID       : ${env.MASTER_INSTANCE_ID}"

                    if (!env.MASTER_INSTANCE_ID || env.MASTER_INSTANCE_ID == 'None') {
                        error("Unable to discover running Kubernetes Master EC2 instance with tag Role=k8s-master in ${AWS_REGION}")
                    }
                }
            }
        }

        // ---------------------------------------------------------------------
        // Stage 2: Authenticate Docker to Amazon ECR
        // ---------------------------------------------------------------------
        stage('ECR Login') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                script {
                    echo "Authenticating Docker CLI to Amazon ECR via IAM Instance Profile..."
                    sh '''
                        set -eu
                        aws ecr get-login-password --region "$AWS_REGION" | \
                            docker login --username AWS --password-stdin "$ECR_REGISTRY"
                    '''
                }
            }
        }

        // ---------------------------------------------------------------------
        // Stage 3: Parallel Docker Image Build & Push to Amazon ECR
        // ---------------------------------------------------------------------
        stage('Docker Build & Push to ECR') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            failFast true
            parallel {
                stage('Build & Push task-service') {
                    steps {
                        sh '''
                            set -eu
                            if aws ecr describe-images \
                                --repository-name task-service \
                                --image-ids imageTag="${IMAGE_TAG}" \
                                --region "${AWS_REGION}" >/dev/null 2>&1; then
                                echo "[INFO] Immutable image task-service:${IMAGE_TAG} already exists in ECR. Skipping build & push and reusing existing artifact."
                            else
                                docker build -t "${TASK_ECR_URL}:${IMAGE_TAG}" ./task-service
                                docker push "${TASK_ECR_URL}:${IMAGE_TAG}"
                            fi
                        '''
                    }
                }
                stage('Build & Push stats-service') {
                    steps {
                        sh '''
                            set -eu
                            if aws ecr describe-images \
                                --repository-name stats-service \
                                --image-ids imageTag="${IMAGE_TAG}" \
                                --region "${AWS_REGION}" >/dev/null 2>&1; then
                                echo "[INFO] Immutable image stats-service:${IMAGE_TAG} already exists in ECR. Skipping build & push and reusing existing artifact."
                            else
                                docker build -t "${STATS_ECR_URL}:${IMAGE_TAG}" ./stats-service
                                docker push "${STATS_ECR_URL}:${IMAGE_TAG}"
                            fi
                        '''
                    }
                }
                stage('Build & Push frontend-service') {
                    steps {
                        sh '''
                            set -eu
                            if aws ecr describe-images \
                                --repository-name frontend-service \
                                --image-ids imageTag="${IMAGE_TAG}" \
                                --region "${AWS_REGION}" >/dev/null 2>&1; then
                                echo "[INFO] Immutable image frontend-service:${IMAGE_TAG} already exists in ECR. Skipping build & push and reusing existing artifact."
                            else
                                docker build -t "${FRONTEND_ECR_URL}:${IMAGE_TAG}" ./frontend-service
                                docker push "${FRONTEND_ECR_URL}:${IMAGE_TAG}"
                            fi
                        '''
                    }
                }
            }
        }

        // ---------------------------------------------------------------------
        // Stage 4: Sync RDS Credentials from AWS Secrets Manager to K8s Secret
        // (Managed out-of-band from Git so no credentials ever enter GitOps repo)
        // ---------------------------------------------------------------------
        stage('Sync RDS Secret to K8s') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                script {
                    echo "Retrieving RDS Master User Secret and updating Kubernetes Secret 'db-credentials'..."
                    // Wrapped in set +x to strictly prevent secrets or sensitive strings from leaking into Jenkins logs
                    sh '''
                        set +x
                        set -eu
                        trap 'rm -f /tmp/ssm-secret-params.json' EXIT

                        echo "[INFO] Fetching RDS master user secret ARN..."
                        RDS_SECRET_ARN=$(aws rds describe-db-instances \
                            --db-instance-identifier rds-prod-postgres \
                            --query "DBInstances[0].MasterUserSecret.SecretArn" \
                            --output text \
                            --region "$AWS_REGION")

                        if [ -z "$RDS_SECRET_ARN" ] || [ "$RDS_SECRET_ARN" = "None" ]; then
                            echo "[ERROR] Could not find MasterUserSecret for RDS instance rds-prod-postgres"
                            exit 1
                        fi

                        echo "[INFO] Retrieving SecretString from AWS Secrets Manager..."
                        SECRET_JSON=$(aws secretsmanager get-secret-value \
                            --secret-id "$RDS_SECRET_ARN" \
                            --query SecretString \
                            --output text \
                            --region "$AWS_REGION")

                        DB_USER=$(echo "$SECRET_JSON" | grep -o '"username": *"[^"]*"' | sed 's/"username": *"//;s/"//')
                        DB_PASS=$(echo "$SECRET_JSON" | grep -o '"password": *"[^"]*"' | sed 's/"password": *"//;s/"//')
                        DB_HOST=$(echo "$RDS_ENDPOINT" | cut -d: -f1)
                        DB_PORT=$(echo "$RDS_ENDPOINT" | cut -d: -f2)

                        DB_NAME=$(aws rds describe-db-instances \
                            --db-instance-identifier rds-prod-postgres \
                            --query "DBInstances[0].DBName" \
                            --output text \
                            --region "$AWS_REGION")
                        if [ -z "$DB_NAME" ] || [ "$DB_NAME" = "None" ]; then
                            DB_NAME="taskdb"
                        fi

                        # Encode special characters in password for valid URL construction
                        ENCODED_PASS=$(python3 -c "import urllib.parse, sys; print(urllib.parse.quote_plus(sys.argv[1]))" "$DB_PASS" 2>/dev/null || python -c "import urllib.parse, sys; print(urllib.parse.quote_plus(sys.argv[1]))" "$DB_PASS")
                        DATABASE_URL="postgresql://${DB_USER}:${ENCODED_PASS}@${DB_HOST}:${DB_PORT}/${DB_NAME}"

                        echo "[INFO] Preparing encoded Kubernetes secret creation payload..."
                        B64_DB_URL=$(printf '%s' "$DATABASE_URL" | base64 | tr -d '\\n')
                        B64_DB_USER=$(printf '%s' "$DB_USER" | base64 | tr -d '\\n')
                        B64_DB_PASS=$(printf '%s' "$DB_PASS" | base64 | tr -d '\\n')

                        # Build the full secret manifest in base64 to eliminate newline and quote escaping issues
                        B64_SECRET_MANIFEST=$(cat <<EOF | base64 | tr -d '\\n'
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: ${K8S_NAMESPACE}
type: Opaque
data:
  DATABASE_URL: ${B64_DB_URL}
  POSTGRES_USER: ${B64_DB_USER}
  POSTGRES_PASSWORD: ${B64_DB_PASS}
EOF
)

                        cat <<EOF > /tmp/ssm-secret-params.json
{
  "commands": [
    "export KUBECONFIG=/etc/kubernetes/admin.conf",
    "echo '${B64_SECRET_MANIFEST}' | base64 -d | kubectl apply -f -"
  ]
}
EOF

                        echo "[INFO] Dispatching secret update to Master EC2 via AWS SSM..."
                        CMD_ID=$(aws ssm send-command \
                            --instance-ids "$MASTER_INSTANCE_ID" \
                            --document-name "AWS-RunShellScript" \
                            --comment "Sync RDS Credentials to K8s Secret" \
                            --parameters file:///tmp/ssm-secret-params.json \
                            --query "Command.CommandId" \
                            --output text \
                            --region "$AWS_REGION")
                        rm -f /tmp/ssm-secret-params.json

                        aws ssm wait command-executed \
                            --command-id "$CMD_ID" \
                            --instance-id "$MASTER_INSTANCE_ID" \
                            --region "$AWS_REGION" || true

                        STATUS=$(aws ssm get-command-invocation \
                            --command-id "$CMD_ID" \
                            --instance-id "$MASTER_INSTANCE_ID" \
                            --query "Status" \
                            --output text \
                            --region "$AWS_REGION")

                        echo "Secret sync execution status: $STATUS"
                        aws ssm get-command-invocation \
                            --command-id "$CMD_ID" \
                            --instance-id "$MASTER_INSTANCE_ID" \
                            --query "StandardOutputContent" \
                            --output text \
                            --region "$AWS_REGION" || true

                        if [ "$STATUS" != "Success" ]; then
                            echo "[ERROR] SSM Command failed with status $STATUS"
                            aws ssm get-command-invocation \
                                --command-id "$CMD_ID" \
                                --instance-id "$MASTER_INSTANCE_ID" \
                                --query "StandardErrorContent" \
                                --output text \
                                --region "$AWS_REGION" || true
                            exit 1
                        fi

                        echo "[SUCCESS] Secret 'db-credentials' successfully synced to namespace ${K8S_NAMESPACE}."
                    '''
                }
            }
        }

        // ---------------------------------------------------------------------
        // Stage 5: Update Kustomize Image Tags & Push to Git (ArgoCD Pull Model)
        // ---------------------------------------------------------------------
        stage('Update GitOps Manifest & Push') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                script {
                    echo "Updating k8s/kustomization.yaml with immutable image tag: ${IMAGE_TAG}..."
                    withCredentials([usernamePassword(
                        credentialsId: 'github-gitops-pat',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_TOKEN'
                    )]) {
                        sh '''
                            set +x
                            set -eu

                            ASKPASS_SCRIPT=$(mktemp /tmp/git-askpass-XXXXXX.sh)
                            trap 'rm -f "$ASKPASS_SCRIPT"' EXIT

                            PY_BIN="python3"
                            command -v python3 >/dev/null 2>&1 || PY_BIN="python"

                            "$PY_BIN" - <<'PYEOF'
import os, pathlib, re, sys

kpath = pathlib.Path("k8s/kustomization.yaml")
text = kpath.read_text(encoding="utf-8")

image_tag = os.environ["IMAGE_TAG"]
updates = [
    ("TASK_IMAGE_PLACEHOLDER", os.environ["TASK_ECR_URL"]),
    ("STATS_IMAGE_PLACEHOLDER", os.environ["STATS_ECR_URL"]),
    ("FRONTEND_IMAGE_PLACEHOLDER", os.environ["FRONTEND_ECR_URL"]),
]

for placeholder, new_name in updates:
    pattern = re.compile(
        r"(- name: " + re.escape(placeholder) + r"\\r?\\n"
        r"\\s+newName:\\s*)[^\\r\\n]+(\\r?\\n"
        r"\\s+newTag:\\s*)[^\\r\\n]+"
    )
    text, count = pattern.subn(lambda m: f"{m.group(1)}{new_name}{m.group(2)}{image_tag}", text)
    if count != 1:
        print(f"[ERROR] Expected exactly 1 image entry for {placeholder} in {kpath}, found {count}", file=sys.stderr)
        sys.exit(1)

kpath.write_text(text, encoding="utf-8")
print(f"[INFO] Updated {kpath} with tag {image_tag}")
PYEOF

                            if git diff --quiet k8s/kustomization.yaml; then
                                echo "[INFO] k8s/kustomization.yaml is already up to date for ${IMAGE_TAG}. Skipping Git commit & push."
                                exit 0
                            fi

                            git config user.name "Jenkins GitOps Bot"
                            git config user.email "jenkins-gitops@local"

                            git add k8s/kustomization.yaml
                            git commit -m "chore(gitops): update prod image tags to ${IMAGE_TAG} [skip ci]"

                            cat <<'EOF' > "$ASKPASS_SCRIPT"
#!/bin/sh
case "$1" in
    *Username*) printf '%s\\n' "$GIT_USER" ;;
    *Password*) printf '%s\\n' "$GIT_TOKEN" ;;
    *)          printf '\\n' ;;
esac
EOF
                            chmod 700 "$ASKPASS_SCRIPT"

                            echo "[INFO] Rebasing onto origin/main and pushing GitOps commit..."
                            GIT_ASKPASS="$ASKPASS_SCRIPT" GIT_TERMINAL_PROMPT=0 git pull --rebase origin main
                            GIT_ASKPASS="$ASKPASS_SCRIPT" GIT_TERMINAL_PROMPT=0 git push origin HEAD:main

                            echo "[SUCCESS] Pushed GitOps tag update (${IMAGE_TAG}) to origin/main. ArgoCD will reconcile shortly."
                        '''
                    }
                }
            }
        }

        // ---------------------------------------------------------------------
        // Stage 6: Production Smoke Tests (Waits for ArgoCD Poll & Rollout)
        // ---------------------------------------------------------------------
        stage('Smoke Test') {
            when {
                expression { env.SKIP_BUILD != 'true' }
            }
            steps {
                script {
                    echo "Running smoke tests against Public ALB DNS: ${env.ALB_DNS} (waiting up to 4 min for ArgoCD sync)..."
                    sh '''
                        set -eu
                        MAX_ATTEMPTS=16
                        SLEEP_SECONDS=15
                        ATTEMPT=1

                        while [ "$ATTEMPT" -le "$MAX_ATTEMPTS" ]; do
                            ALL_OK=1
                            echo "[Attempt ${ATTEMPT}/${MAX_ATTEMPTS}] Checking ALB endpoints..."

                            for PATH_CHECK in "/healthz" "/" "/api/tasks" "/api/stats"; do
                                CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "http://${ALB_DNS}${PATH_CHECK}" || true)
                                echo "  GET ${PATH_CHECK} -> HTTP ${CODE}"
                                if [ "$CODE" != "200" ]; then
                                    ALL_OK=0
                                fi
                            done

                            if [ "$ALL_OK" -eq 1 ]; then
                                echo "=========================================================="
                                echo " [SUCCESS] All Stage 3 Microservices Verified & Healthy!   "
                                echo "=========================================================="
                                exit 0
                            fi

                            if [ "$ATTEMPT" -lt "$MAX_ATTEMPTS" ]; then
                                echo "[INFO] Waiting ${SLEEP_SECONDS}s for ArgoCD sync & rollout before retry..."
                                sleep "$SLEEP_SECONDS"
                            fi
                            ATTEMPT=$((ATTEMPT + 1))
                        done

                        echo "[ERROR] Smoke tests did not all return HTTP 200 within $((MAX_ATTEMPTS * SLEEP_SECONDS))s."
                        exit 1
                    '''
                }
            }
        }
    }

    post {
        failure {
            script {
                if (env.SKIP_BUILD != 'true') {
                    echo "[ALERT] Pipeline execution failed! Rollback is managed via GitOps/ArgoCD:"
                    echo "  1. Inspect sync/health: kubectl get applications -n argocd && kubectl get pods -n ${K8S_NAMESPACE}"
                    echo "  2. Revert the bad commit: git revert <commit-sha> && git push origin main"
                    echo "  3. ArgoCD automated self-heal will reconcile the previous immutable image tags."
                }
            }
        }
        always {
            script {
                echo "Cleaning up local build workspace and dangling Docker images..."
                sh '''
                    docker image prune -f || true
                    rm -f /tmp/ssm-secret-params.json /tmp/git-askpass-*.sh || true
                '''
            }
        }
    }
}
