# i2i Academy - Containerization Homework

Bu proje, i2i Academy kapsamında hazırlanan temel bir Docker ve Docker Compose uygulamasıdır. `Nginx` web sunucusu kullanılarak statik bir HTML sayfasının (`index.html`) konteyner içerisinde sunulmasını sağlar.

## İçerik
- `docker-compose.yml`: Nginx servisini ve port yönlendirmelerini (8080:80) yapılandırır.
- `index.html`: Konteyner üzerinden sunulan web sayfası.

## Çalıştırma

Docker ve Docker Compose sisteminizde yüklüyse, aşağıdaki komutla servisi başlatabilirsiniz:

```bash
docker-compose up -d
```

Servis başladıktan sonra tarayıcınızdan `http://localhost:8080` adresine giderek sayfayı görüntüleyebilirsiniz.

Konteyneri durdurmak için:
```bash
docker-compose down
```
