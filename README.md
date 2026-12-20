# Bilişim Kulübü Web Sunucusu

* **Hazırlayan:** Elif Nur ÖZTÜRK
* **Yayın Portu:** 8012

## Yapılan Adımlar

* **Adım 0:** GitHub üzerinde herkese açık bir depo oluşturdum, SSH anahtarımı tanımladım ve depoyu yerel ortamıma klonladım.
* **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarını kullanarak sunucunun donanım ve ağ bilgilerini inceleyip kaydettim.
* **Adım 2:** `kulup` grubunu oluşturdum, `/srv/kulup` dizinini açtım ve sahiplik ile `775` erişim izinlerini ayarladım.
* **Adım 3:** Nginx web sunucusunu kurdum, yapılandırma dosyasında dinleme portunu `8012` ve kök dizini `/srv/kulup` olarak güncelledim.
* **Adım 4:** Duyuruları HTML sayfasına dönüştüren `duyuru.sh` betiğini yazdım ve `crontab` ile her 5 dakikada bir çalışacak şekilde zamanladım.
* **Adım 5:** `ss`, `curl` ve web tarayıcısı üzerinden ilgili portun dinlendiğini ve `200 OK` yanıtı verdiğini doğruladım.
* **Adım 6:** `journalctl` ve `tail` komutlarıyla Nginx servis ve erişim günlüklerinin son 5 satırını kontrol ettim.
* **Adım 7:** `/srv/kulup` dizinini `tar` komutu ile tarih damgalı `.tar.gz` arşivi olarak `~/yedek` klasörüne yedekledim.

## Yapay Zekâ Kullanımı

Kurulum adımlarının takibinde, komutların işlevlerini anlamada ve karşılaştığım WSL kurulum hatasını çözmede yapay zekâ desteğinden yararlandım; tüm komutları terminalde kendim çalıştırarak çıktıları doğruladım.
