mythes-tr ile Microsoft Word ve benzeri ticari ofis yazılımlarında yer alan Türkçe eş anlamlı kelimeler sözlüğünün başta LibreOffice'e olmak üzere tüm özgür ofis yazılımlarına kazandırılması amaçlanıyor.

Bu amaç ancak gelecek katkılarla gerçekleştirilebilir. Aşağıda mythes-tr'ye hangi alanlarda nasıl katkı verebileceğinizi öğrenebilirsiniz.

# Kelime Katkısı
## Otomatik Form Aracılığıyla
Bilgisayar dünyasıyla pek içli dışlı olmayan ama Türkçe ile ilgili olduğundan katkı vermek isteyenler için Google'nin ofis araçlarıyla oluşturulmuş [basit bir form](https://docs.google.com/spreadsheet/viewform?formkey=dEx0cFRNX29oRnBEWDlKU3JQMlBiU3c6MQ) ve buradaki girdilerden oluşturulmuş [bir elektronik tablo](https://docs.google.com/spreadsheet/ccc?key=0AtGEUIK8SxtJdEx0cFRNX29oRnBEWDlKU3JQMlBiU3c) hazırlanmıştır. Biraz elle biraz da otomatik olarak buradaki verilerden gerekli şekilde biçimlendirilmiş sözlük elde edilebiliyor. Yalnız burada bir sınırlamaya gidilerek sadece üç anlam grubu oluşturulabilmesi ayarlanmıştır. Bundan daha çoğu için alternatif yöntemlerden birinin tercihi daha mantıklıdır. Bu yöntem en basiti olmakla birlikte en pratiği değildir. Yapabiliyorsanız diğer yöntemleri tercih etmeniz tavsiye edilir.

### Süreç
Katkıcılar form aracılığıyla istedikleri zaman eş anlamlı kelime girişi yapar ve projeden sorumlu olan kişi de belli aralıklarla elektronik tabloyu kontrol ederek buraya eklenmiş kelimeleri ana sözlüğe geçirir ve sonrasında da elektronik tablodaki ana sözlüğe eklenmiş girdileri siler.

## Proje Sayfasından Kayıt Açarak
Kelime katkısı vermek isteyenlerin için en iyi yöntemlerden biri proje sayfası üzerinden [kayıt açmaktır](https://github.com/maidis/mythes-tr/issues). Buradan çeşitli kelimeler için düzenlenmiş haldeki dosyalar gönderilebilir. Bunlar da proje deposuna yazma hakkı olan kişi veya kişilerce kontrol edilip ana sözlük dosyasına eklenebilir.

### Yöntemler
Önümüzde bir yol haritası olabilmesi ve çalışmaların birbirini tekrar eder yapıya düşmemesi için bir kelime listesi kullanılmaktadır. Elimizde yaklaşık 90 bin kelimelik bir liste vardır. Bu kelime listesi sayesinde gönüllüler, üzerinde çalışmak istedikleri kelime aralıklarını belirtebilir ve aynı kelimeler üzerinde başka kimseler de aynı anda çalışmamış olur. Eşanlamlıları yazılan kelimeler de tamamen listeden çıkarılarak ilerleme gözlenebilir.

Veriler dizininde ayrıca yararlanılabilecek başka kaynaklar da yer almaktadır. Benzer bir düşüncenin sonuçları doğal dil işleme grubu Kemik'in [Veri Kümelerimiz](http://www.kemik.yildiz.edu.tr/?id=28) sayfasında görülebilir.

Proje sayfasında yer alan ikinci dizinse [betikler](https://github.com/maidis/mythes-tr/tree/master/betikler)'dir. Burada sözlük veritabanını düzenlemek veya farklı biçimlere çevirmek için küçük araçlar ve çevrimiçi sözlüklerden yararlanmak için indirme araçları bulunabilir.

### Süreç
Sözlüğün bu en son halini test etmek isteyenler proje sayfasındaki [şu arşiv dosyasını](https://github.com/downloads/maidis/mythes-tr/th_tr_TR_v2.tar.gz) indirebilir. Arşivi indirip açtıktan sonra içinden çıkan th_tr_TR_v2.dat ve th_tr_TR_v2.idx dosyalarını /usr/share/mythes dizinine kopyalamanız gerekiyor. Daha sonra sözlüğü LibreOffice ve diğer uyumlu ofis araçlarıyla kullanabilirsiniz. Tüm bunların öncesinde dağıtımınızın deposundan mythes paketini yüklediğinizden ve kullanacağınız uygulamada mythes'i etkinleştirdiğinizden emin olunuz.

Sözlüğün kesinlikle kullanılabilecek seviyede olmadığını da lütfen unutmayınız. Otomatik yöntemlerle oluşturulduğu için binlerce hatta on binlerce hata barındırıyor olabilir şu anda.

[kelime-listesi.txt](https://raw.github.com/maidis/mythes-tr/master/veriler/kelime-listesi.txt) dosyasından kelime aralıkları seçip bu kelimelerin eşanlamlılarının çıkarılmasına yardım edebilirsiniz.

Üzerinde çalışmak istediğiniz kelime aralığına karar verdikten sonra [durum takip sistemini](https://github.com/maidis/mythes-tr/issues) kontrol edin. Başka biri bu kelime aralığı (ör: gıpta kelimesinden gidiş kelimesine kadar olan kelimeler) üzerinde çalışıyorsa başka bir kelime aralığı seçmeniz gerekmektedir. Kimsenin üzerinde çalışmadığı bir kelime aralığı seçtiğinize emin olduktan sonra bu kelime aralığınını diğer katkıcılara bildirmek için bir kayıt açınız.

Çalışmalarınızı yaparken [th_tr_TR_v2.dat](https://raw.github.com/maidis/mythes-tr/master/th_tr_TR_v2.dat) dosyası üzerinde çalışınız. Burada yer alan ve otomatik eklemelerle gelen eş anlamlı kelimeler az da olsa işinize yarayacaktır.

Burada yazılı ve çevrimiçi kaynaklardan yararlanarak eksik eşanlamlıları eklemeniz, yanlış yazılmış kelimeleri düzeltmeniz ve bir kelimenin eş anlamlısı olmayan kelimeleri silmeniz gerekmektedir. Bunları yaptıktan sonra eşanlamlı kelimeleri anlam gruplarına ayırmalısınız (örneğin aba hem abla veya anne anlamında hem de bir giyecek türü anlamındadır, bu yüzden aba'nın iki farklı anlam grubu vardır) ve her anlam grubunun sözcük türünü (ör: isim için noun, fiil için verb, sıfat için adj ve zarf için adv) belirtmelisiniz.

Tüm bunları yaptıktan sonra çalışmanızı içeren kısımları açtığınız kayda ekleyebilirsiniz. Projeden yetkili biri de bunları son bir kontrol ederek ana sözlük dosyasına yazacaktır.

Sonra üzerinde çalıştığınız kelime aralığı kelime-listesi.txt dosyasından silinecektir ve Kayıt çözüldü olarak kapatılacaktır.

En sonunda da isminiz [THANKS](https://raw.github.com/maidis/mythes-tr/master/THANKS) dosyasına yaptığınız işle birlikte yazılacaktır.

## Yararlanılabilecek Kaynaklar
Aşağıda katkı vermek isteyeceklerin yararlanabileceği bazı kaynaklar listelenmiştir:

### Basılı kitaplar
* [Türkçe'de Eş ve Karşıt Anlamlılar Sözlüğü](http://books.google.com.tr/books?id=chVmAAAAMAAJ)
* [Eşanlamlı Sözcükler ve Karşıt Anlamları Sözlüğü](http://books.google.com.tr/books?id=jC9kAAAAMAAJ)
* [Altın Eşanlamlı ve Karşıt Anlamlı Kelimeler Sözlüğü](http://books.google.com.tr/books?id=dzHWAAAAMAAJ)

### Türkçe Eşanlamlı kelimeler sözlüğüne sahip sözlük ve ofis araçları
* [MoonStar Türkçe Dil Kılavuzu](http://www.inndir.com/MoonStar-Sozluk-372p.html)
* [Microsoft Office](http://office.microsoft.com/tr-tr/)

### Çevrimiçi Türkçe Eşanlamlı kelimeler sözlüğü
* [Türk Dil Kurumu Eş ve Yakın Anlamlı Kelimeler Sözlüğü](http://www.tdk.gov.tr/index.php?option=com_esanlamlar)
* [Dokuz Eylül Üniversitesi Dilbilim Bölümü Eş ve Yakın Anlamlı Kelimeler Sözlüğü](http://nlpapps.cs.deu.edu.tr/esveyakin/)
* [bilgiSözlük](http://sozluk.bilgiportal.com/)

### Diğer çevrimiçi sözlükler
* [Vikisözlük](http://tr.wiktionary.org/)
* [Ekşi Sözlük](http://www.eksisozluk.com/)
* [TDK Güncel Türkçe Sözlük](http://www.tdk.org.tr/index.php?option=com_gts&view=gts&Itemid=71)
* [TDK Büyük Türkçe Sözlük](http://tdkterim.gov.tr/bts/)

# Test
Sözlüğe eşanlamlı kelimeler eklemek sizin için zor göründüyse daha basit ama yine aynı şekilde önemli olan test konusunda katkı vermeyi düşünebilirsiniz. Bunun için yapmanız gerekenler sözlüğün en son halini indirmek, indeks dosyasını üretmek ve ilgili dizine kopyalayarak LibreOffice üzerinde hem yazım hem de anlam yönünden bir hata olup olmadığını kontrol etmek.

Bulduğunuz hataları proje sayfasındaki durum takip sistemi üzerinden [anlam hatası](https://github.com/maidis/mythes-tr/issues?labels=anlam+hatas%C4%B1) veya [yazım hatası](https://github.com/maidis/mythes-tr/issues?labels=yaz%C4%B1m+hatas%C4%B1) etiketlerini kullanarak bildirebilirsiniz.

Bir kelime için yeterli eşanlamlı kelime olmadığını düşündüğünüzde de [iyileştirme](https://github.com/maidis/mythes-tr/issues?labels=iyile%C5%9Ftirme) etiketiyle yeni önerilerinizi gönderebilirsiniz.

Sözlüğün en son halini test etmek isterseniz indeksi kendiniz oluşturmalısınız. Bunu yapmak istemezseniz düzenli aralıklarla güncellenecek olan [arşiv dosyalarını](https://github.com/maidis/mythes-tr/downloads) da kullanabilirsiniz.

# Tanıtım
Böyle bir projeye başlandığından daha çok kişinin haberdar olması için günlüğünüz veya sosyal ağlardaki hesaplarınız üzerinden tanıtım yazıları yazabilirsiniz. Böylece hem proje daha çok katkıcı bulabilir hem de böyle bir sözlüğe ihtiyacı olanlar ilerleyen zamanda ortaya çıkacak sözlükten yararlanabilir.

# Paketleme
Sözlükteki kelimeler binli sayılara ulaştığı zaman paketleme konusu da düşünülmeli. Türkçe eşanlamlı kelimeler sözlüğü hem GNU/Linux dağıtımlarının depolarına eklenmeli hem de Windows kullanıcılarının da kolayca kullanabilmesi için [LibreOffice eklentisi](http://extensions.libreoffice.org/extension-center) biçiminde paketlenmeli.

Depoda indeks dosyası bulunmamaktadır. Çünkü bu dosya bulunsaydı sözlüğe tek bir yeni kelime bile eklense her seferinde depoda sözlük ve indeksi eşzamanlamak gerekecekti. İndeks dosyası sadece arşivlere eklenmektedir. Hatta ileride make veya cmake kullanılarak derleme ve kurulum işlemlerinin de kullanıcının sisteminde gerçekleştirilmesi sağlanabilir. Bu paketçilerin de işini kolaylaştıracaktır.

# Maddi Destek
Projede kişilerden gelecek maddi desteğe pek sıcak bakılmamaktadır. Yine de kişisel olarak maddi anlamda bir şeyler yapmayı çok istiyorsanız projedeki kişilere yukarıda bahsi geçen sözlükleri ve dilbilgisi, programlama, yapay zeka hakkındaki çeşitli kitapları hediye edebilirsiniz. Projedeki kişileri ve hediye edebileceğiniz kitapları [Kitap İstek Listesi](https://github.com/maidis/mythes-tr/wiki/Kitap%C4%B0stekListesi)'nden görebilirsiniz.

# İletişim
En önemli katkı alanı iletişimdir. Doğru kişi ve kurumlarla etkili iletişim bu projenin başarısını büyük oranda etkileyecektir. İletişim süreçleri sonunda projeye muazzam maddi destek, iş gücü desteği ve veri kaynağı desteği kazandırılabilir.

Maddi destek olarak [Fatih Projesi](http://fatihprojesi.meb.gov.tr/) düşünülebilir. Oluşturacağımız eş anlamlı kelimeler sözlüğü hem öğrencilerin kullanacağı özgür ofis yazılımlarında yer alacak hem de istenirse küçük değişikliklerle doğrudan bir sözlük uygulamasına dahil edilebilir. Fatih Projesi hakkında bir şeyler yapabileceğinizi düşünüyorsanız [şu kayıtta](https://github.com/maidis/mythes-tr/issues/1) belirtebilirsiniz. Maddi destek sağlayacak başka yerler de bulunmaya çalışılabilir.

İş gücü desteği alabileceğimiz pek çok yer var:
* Özgür yazılım toplulukları ([LibreOffice Türkiye](http://tr.libreoffice.org/), [Özgürlükİçin](http://www.ozgurlukicin.org/), [Pardus-Linux.Org](http://www.pardus-linux.org/), [Ubuntu Türkiye](http://www.ubuntu-tr.net/)...)
* Üniversitelerin bilgisayar ve edebiyatla ilgili bölümleri
* Edebiyat toplulukları
* [Doğal dil işleme grupları](https://www.google.com.tr/search?q=do%C4%9Fal+dil+i%C5%9Fleme+grubu)

Veri kaynağı desteği her şeyin seyrini değiştirebilecek güçte. Şu ana kadar yapılmış çalışmaları kullanmak için izin alabilirsek her şeye sıfırdan başlamamış oluruz. Bu da bizi epey bir önden başlatmış olur.