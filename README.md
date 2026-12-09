# Session 15 - Bài tập 2: Tối ưu hóa chu kỳ Scrape Prometheus

Dự án khắc phục sự cố Prometheus tiêu thụ quá nhiều CPU/RAM và báo lỗi overload bằng cách tối ưu hóa `scrape_interval` và `evaluation_interval` từ `1s` lên `15s`, sau đó hot-reload qua API mà không làm gián đoạn dữ liệu Grafana.

---

## 🛠️ Thay đổi cấu hình (`prometheus/prometheus.yml`)

```yaml
global:
  scrape_interval: 15s      # Đã tối ưu từ 1s -> 15s
  evaluation_interval: 15s  # Đã tối ưu từ 1s -> 15s

scrape_configs:
  - job_name: 'backend-app'
    static_configs:
      - targets: ['backend:8080']
```

---

## 🚀 Các bước thực hiện & Reload

```bash
# 1. Kiểm tra cú pháp cấu hình:
docker run --rm -v $(pwd)/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:v2.48.0 check config /etc/prometheus/prometheus.yml

# 2. Reload cấu hình Prometheus qua API (Zero Downtime):
curl -X POST http://localhost:9090/-/reload

# 3. Xác nhận chu kỳ scrape mới (15s):
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[0] | {job: .labels.job, scrapeInterval, health}'
```

---

## 🖼️ Minh chứng hoàn thành (Proofs)

Các ảnh chụp màn hình minh chứng nằm trong `homework/session_15/exercise_02/`:
1. `prometheus_1s_overload_diagnosis_proof.png`: Chẩn đoán cấu hình `1s` gây CPU/RAM cao và cảnh báo overload.
2. `prometheus_yml_15s_optimization_proof.png`: Sửa `scrape_interval` & `evaluation_interval` thành `15s` và kiểm tra cú pháp `SUCCESS`.
3. `prometheus_reload_and_reduced_load_proof.png`: Reload cấu hình qua `POST /-/reload`, xác nhận `scrapeInterval: "15s"` và CPU/RAM giảm rõ rệt.
