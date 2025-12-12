# Hướng dẫn Deploy lên Google Cloud Platform (GCP)

## Tổng quan

Project này sẽ được deploy lên **Cloud Run** - dịch vụ serverless của GCP, phù hợp với ứng dụng Node.js có WebSocket.

## Yêu cầu

- Tài khoản Google Cloud với billing đã kích hoạt
- [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) đã cài đặt
- Docker (optional - để test local)

## Bước 1: Chuẩn bị GCP Project

```bash
# Đăng nhập vào GCP
gcloud auth login

# Tạo project mới (hoặc chọn project có sẵn)
gcloud projects create healing-api-prod --name="Healing API"

# Set project hiện tại
gcloud config set project healing-api-prod

# Kích hoạt các API cần thiết
gcloud services enable cloudbuild.googleapis.com
gcloud services enable run.googleapis.com
gcloud services enable containerregistry.googleapis.com
gcloud services enable secretmanager.googleapis.com
```

## Bước 2: Cấu hình Database

### Option A: Sử dụng Cloud SQL (PostgreSQL)

```bash
# Tạo Cloud SQL instance
gcloud sql instances create healing-db \
  --database-version=POSTGRES_15 \
  --tier=db-f1-micro \
  --region=asia-southeast1 \
  --root-password=YOUR_ROOT_PASSWORD

# Tạo database
gcloud sql databases create healing --instance=healing-db

# Tạo user
gcloud sql users create healing_user \
  --instance=healing-db \
  --password=YOUR_USER_PASSWORD
```

Connection string cho Cloud SQL:
```
DATABASE_URL=postgres://healing_user:YOUR_USER_PASSWORD@/healing?host=/cloudsql/PROJECT_ID:asia-southeast1:healing-db
```

### Option B: Giữ nguyên Neon (External Database)

Nếu muốn tiếp tục dùng Neon, chỉ cần giữ nguyên `DATABASE_URL` hiện tại.

## Bước 3: Cấu hình Secret Manager

Lưu các biến môi trường nhạy cảm vào Secret Manager:

```bash
# Tạo secrets
echo -n "your-jwt-secret" | gcloud secrets create JWT_SECRET --data-file=-
echo -n "your-database-url" | gcloud secrets create DATABASE_URL --data-file=-
echo -n "your-gemini-api-key" | gcloud secrets create GEMINI_API_KEY --data-file=-
echo -n "your-cloudinary-url" | gcloud secrets create CLOUDINARY_URL --data-file=-
echo -n "your-smtp-pass" | gcloud secrets create SMTP_PASS --data-file=-
echo -n "your-momo-secret" | gcloud secrets create MOMO_SECRET_KEY --data-file=-

# Cấp quyền cho Cloud Run service account
PROJECT_NUMBER=$(gcloud projects describe $(gcloud config get-value project) --format='value(projectNumber)')
gcloud secrets add-iam-policy-binding JWT_SECRET \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
# Lặp lại cho các secrets khác...
```

## Bước 4: Deploy lên Cloud Run

### Cách 1: Deploy thủ công (Khuyến nghị cho lần đầu)

```bash
# Build và push image
gcloud builds submit --tag gcr.io/$(gcloud config get-value project)/healing-api

# Deploy lên Cloud Run
gcloud run deploy healing-api \
  --image gcr.io/$(gcloud config get-value project)/healing-api \
  --platform managed \
  --region asia-southeast1 \
  --allow-unauthenticated \
  --port 8080 \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 10 \
  --timeout 300 \
  --set-env-vars "NODE_ENV=production" \
  --set-env-vars "PORT=8080" \
  --set-env-vars "ALLOWED_ORIGINS=https://your-frontend.com" \
  --set-secrets "DATABASE_URL=DATABASE_URL:latest" \
  --set-secrets "JWT_SECRET=JWT_SECRET:latest" \
  --set-secrets "GEMINI_API_KEY=GEMINI_API_KEY:latest" \
  --set-secrets "CLOUDINARY_URL=CLOUDINARY_URL:latest"
```

### Cách 2: Deploy tự động với Cloud Build

Kết nối repository với Cloud Build:

```bash
# Tạo trigger từ GitHub/GitLab
gcloud builds triggers create github \
  --repo-name=healing-be \
  --repo-owner=YOUR_GITHUB_USERNAME \
  --branch-pattern="^main$" \
  --build-config=cloudbuild.yaml
```

## Bước 5: Cấu hình WebSocket cho Cloud Run

Cloud Run hỗ trợ WebSocket nhưng cần cấu hình thêm:

```bash
# Tăng timeout cho WebSocket connections
gcloud run services update healing-api \
  --region asia-southeast1 \
  --timeout 3600 \
  --session-affinity
```

## Bước 6: Cấu hình Domain (Optional)

```bash
# Map custom domain
gcloud run domain-mappings create \
  --service healing-api \
  --domain api.yourdomain.com \
  --region asia-southeast1
```

## Bước 7: Chạy Migration

```bash
# Chạy migration từ local (kết nối đến Cloud SQL)
# Hoặc tạo Cloud Run Job cho migration

gcloud run jobs create healing-migrate \
  --image gcr.io/$(gcloud config get-value project)/healing-api \
  --region asia-southeast1 \
  --set-secrets "DATABASE_URL=DATABASE_URL:latest" \
  --command "node" \
  --args "scripts/migrate.js,up"

# Chạy job
gcloud run jobs execute healing-migrate --region asia-southeast1
```

## Kiểm tra Deployment

```bash
# Lấy URL của service
gcloud run services describe healing-api --region asia-southeast1 --format='value(status.url)'

# Test health endpoint
curl https://YOUR_CLOUD_RUN_URL/health

# Test database connection
curl https://YOUR_CLOUD_RUN_URL/dbtest
```

## Monitoring & Logs

```bash
# Xem logs
gcloud run services logs read healing-api --region asia-southeast1

# Hoặc xem trên Console
# https://console.cloud.google.com/run/detail/asia-southeast1/healing-api/logs
```

## Chi phí ước tính

Cloud Run tính phí theo:
- CPU: $0.00002400/vCPU-second
- Memory: $0.00000250/GiB-second
- Requests: $0.40/million requests

Với min-instances=0, bạn chỉ trả tiền khi có request.

## Troubleshooting

### Lỗi "Container failed to start"
- Kiểm tra PORT phải là 8080
- Kiểm tra logs: `gcloud run services logs read healing-api`

### Lỗi kết nối Database
- Nếu dùng Cloud SQL, đảm bảo đã thêm Cloud SQL connection
- Kiểm tra DATABASE_URL format

### WebSocket không hoạt động
- Đảm bảo đã bật session-affinity
- Tăng timeout lên 3600s

## Cấu trúc files đã tạo

```
├── Dockerfile              # Container image config
├── .dockerignore           # Files to exclude from image
├── cloudbuild.yaml         # CI/CD pipeline config
└── .env.production.example # Production env template
```
