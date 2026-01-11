# Git - Kurulum & Terminal Temelleri 

## Terminal (Komut Satırı) Temel Komutları (Day 1)

### Klosör ve Konum Komutları 
- 'pwd' Bulunduğun dizinin (klosörün) yolunu gösterir. 
- 'ls'Bulunduğun klosördeki dosya ve klosörleri listeler. 
- 'cd klaorAdi' Belirtilen klosöre girer. 
 * cd.. Bir üst (önceki) klosöre geri döner. 
 * cd/yol/klosör Belirli bir dizine doğrudan gider. 

### Klosör ve Dosya Oluşturma 
- 'mkdir klosorAdi' yeni bir klosör oluşturur. 
- "touch dosyaAdi' yeni bir dosya oluşturur. 

### Silme Komutları 
- 'rm dosyaAdi' Dosyayı siler. 
- 'rm -r klosörAdi' Klosörü ve içindekileri siler. 
- 'rm -rf klosorAdi' Zorla siler. (Geri dönüşü yok.)

### Ekran Temizleme
- 'clear' Terminal ekranını temizler. 

### Git İlk Yapılandırma (Config)
Git commit'lerde kimin işlem yaptığını bilmek ister. Bu yüzden isim ve e-posta tanımlar. 
* Kullanıcı adı ayarlama : git config --global user.name "Ad Soyad"
* Kullanıcı maili ayarlama : git config --global user.email "mail@example.com"

# Git - Temel Git Komutlaro (Day 2)

## Commit Nedir?
- Commit, yapılan değişiklerin **kaydedilmiş bir versiyonudur**.
- Her commit, projenin o anki halinin bir fotoğrafı gibidir. 
- Commitler sayesinde geriye dönebiliriz. Kimin ne yaptığını görebiliriz. 
--
## Branch (Dallanma Nedir?)
- Branch, ana koddan ayrılarak **paralel bir çalışma alanı** oluşturur. 
- Aynı anda birden fazla kişi: 
 - Farklı özellikler (örneğin mesajlaşma, fotoğraf yükleme)
 - Farklı dosyalar 
 üzerinde çalışabilir. 
 - Ana kod zarar görmeden üzerinde deneme yapmayı sağlar. 

## 'git status'
- Çalışma klasörünün **güncel durumunu** gösterir. 
- Şunları söyler: 
 - Değişen dosyalar var mı? 
 - Staging alanına eklenen dosyalar hangileri? 
 - Commit edilmeye hazır mı ? 

## 'git init'
- Bulunduğun klosörü **Git repositiory** haline getirir. 
- İlk kez çalıştırıldığında :
 - ' .git' adlı **gizli bir klosör** oluşturur.
- Bu klosör Git'in tüm geçmişini tutar.   

## 'git add' 
- Dosyaları stagibg alanına ekler. 
- Commit'e hazırlanma adımıdır. 
* git add dosyaAdi.txt şeklinde kullanılır. 

## 'git commit' 
- Staging alanındaki değişikleri kalıcı olarak kaydeder. 
* git commit -m "ilk commit" (mesajla birlikte önerilen kullanım)

## 'git log' 
- Yapılan commit'lerin geçmişini gösterir. 
- Kim, ne zaman, hangi mesajla commit atmış görebiliriz. 

### Dizin Değiştirme 
- cd Desktop, cd gitkursu Bu komutlarla ilgili klosöre geçiş yapılır. 

## '.gitignore' 
- Git'in takip etmesini istemediğimiz dosyaları belirtir. 

# Git : Branch, Merge ve Stach (Day 3)

## Branch Türleri (İsimlendirme mantığı)

## 'main ' / 'master' 
- Projenin **ana ve stabil** dalıdır. 
- Çalışan, yayınlanabilir kod burada olur. 

## 'feat' (feature)
- Yeni bir özellik geliştirmek için açılır. 
- Örnek: mesajlaşma, fotoğraf yükleme. 
- Genelde iş bitince 'main' ile birleştirilir.

## 'hotfix'
- Acil hata düzeltmeleri için kullanılır. 
- Canlı sistemdeki problemi hızlıca çözmek içindir. 

## Merge Nedir? 
- İki farklı branch'te yapılan çalışmaları **birleştirme işlemidir**. 
- Örnek: 'feat' branch'inde yeni özellik yazıldı. 'main' branch'ine aktarılır. (git merge feat)

## 'git switch' 
- Branch değiştirmek için kullanılır. 
- Daha okunabilir ve güvenlidir. (git switch main)

## Fast-Forward Merge Nedir? 
- main branch'inde hiç değişiklik yoksa feat branch'inde ilerleme varsa Merge sırasında Git: main'i ileri alır, yeni bir commit oluşturmaz. 

## Merge Conflict Nedir? 
- Git, iki branch'te aynı satırda farklı değişiklikler görürse: hangisini seçeceğini bilemez, birleştirmeyi durdurur. 

## 'git commit -a'
- Takip edilen (git add yapılmış) dosyaları: otomatik olarak staging'e ekler, commit alır. 

## Stash Nedir? 
- Yarım kalmış değişiklikleri geçici olarak kenara koymak. 
- Branch değiştirmek istediğinde çok işe yarar. (git stash)

## 'git stash pop' 
- En son yakalanan değişiklikleri geri getirir.
- Aynı zamanda stash listesinden siler. 

## 'git stash clear' 
- Tüm stash'leri siler. 

# Git : Geçmişe Dönme, Reset, Revert ve Rebase

## 'git checkout'
- Geçmişteki bir commit'e **geçici olarak gitmek** için kullanılır.
- Projenin o anki halini görmek ve incelemek içindir. (kalıcı değişiklik yapmaz)

## 'git reset' vs 'git revert'

# 'git reset' 
- Commit geçmişini geri alır. 
- Tarihi değiştirir. 

# 'git revert' 
- Geçmişi silmez.
- Eski commit'i tersine alan yeni bir commit oluşturur. 

## 'git diff' 
- Dosyalar arasındaki farkları gösterir. 

## Rebase Nedir?
- Branch geçmişini daha düz ve temiz hale getirir. 
- Merge commit'lerini ortadan kaldırabilir. (Daha önce başkaları ile paylaştığın commit'lerde rebase yapılmaz.)

# Git : GitHup ve Remote Repository 

## GitHup Nedir? 
- GitHup, Git reporlarının **internet üzerindeki halidir. 
- Kodları: saklamak, paylaşmak ve başkaları ile birlikte geliştirmek için kullanılır. 

## Repository (Repo)
- Bir projenin GitHup'daki klosörüdür. 
- Public -> herkes görür. 
- Private -> sadece sen (ve davet ettiklerin)

## 'git push' 
- Lokal commit'leri GitHup'a gönderir. 

## 'git push -u' Ne işe Yarar?
- İlk push'ta kullanılır. 
- Lokal branch ile remote branch'i eşleştirir. 
- Sonrasında sadece git push yeterli olur. 

# 'git pull' 
- GitHup'daki değişiklikleri alır ve aynı anda merge yapar. (git pull)

# 'git fetch' 
- GitHup'daki değişiklikleri sadece getirir. 
- Dosyalara dokunmaz. 
- İnceleme yapmana izin verir. 

# 'pull request' PR
- Yapılan değişiklerin projeye ekler misin diye sorar.
- Kod doğrudan eklenmez. İncelenir ve onaylanırsa merge edilir. 

# 'git clone'
- Var olan bir GitHup reposunun bilgisayara kopyalanmasıdır. (git clone <repo-url>)

# Fork Nedir?
- Başkasının reposunun kendi GitHup hesabına kopyalanmasıdır. Orjinal repo değişmez. 

# Readme
- Proje açıklaması. 