# Bilişim Kulübü Web Sunucusu

* **Hazırlayan:** Elif Nur ÖZTÜRK
* **Yayın Portu:** 8012

## Yapılan Adımlar

* **Adım 0:** GitHub üzerinde herkese açık depo oluşturuldu, SSH anahtarı tanımlandı ve depo yerel ortama klonlandı.
* **Adım 1:** `free`, `df`, `nproc` ve `ip` komutları kullanılarak sunucunun donanım ve ağ bilgileri incelenip kaydedildi.
* **Adım 2:** `kulup` grubu oluşturuldu, `/srv/kulup` dizini açılarak sahiplik ve `775` erişim izinleri ayarlandı.
* **Adım 3:** Nginx web sunucusu kuruldu, yapılandırma dosyasında dinleme portu `8xxx` ve kök dizin `/srv/kulup` olarak güncellendi.
* **Adım 4:** Duyuruları HTML sayfasına dönüştüren `duyuru.sh` betiği yazıldı ve `crontab` ile her 5 dakikada bir çalışacak şekilde zamanlandı.
* **Adım 5:** `ss`, `curl` ve web tarayıcısı üzerinden ilgili portun dinlendiği ve `200 OK` yanıtı verdiği doğrulandı.
* **Adım 6:** `journalctl` ve `tail` komutlarıyla Nginx servis ve erişim günlüklerinin son 5 satırı kontrol edildi.
* **Adım 7:** `/srv/kulup` dizini `tar` komutu ile tarih damgalı `.tar.gz` arşivi olarak `~/yedek` klasörüne yedeklendi.

## Yapay Zekâ Kullanımı

Kurulum adımlarının takibinde, komutların işlevlerini anlamada ve karşılaşılan WSL kurulum hatasını çözmede yapay zekâ desteğinden yararlanıldı; tüm komutlar terminalde bizzat çalıştırılarak çıktıları doğrulandı.
