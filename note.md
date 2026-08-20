# Seattle Airbnb Performance Analysis

## 1. Layihənin Məqsədi
Bu layihənin məqsədi Seattle şəhəri üzrə Airbnb elanlarının qiymət dinamikasını, məşğulluq dərəcələrini, qonşuluqlar arası gəlir potensialını və qonaq rəylərinin təsirini təhlil edərək investorlar və ev sahibləri üçün operativ strategiyalar hazırlamaqdır.

## 2. Metodologiya
* **Data Təmizlənməsi:** `listings.csv` və `calendar.csv` faylları üzərində simvol təmizləmələri, tip çevirmələri həyata keçirildi və calendar faylındakı qiymət boşluqları elanların öz median qiymətləri ilə dolduruldu.
* **Təhlil Texnikaları:** Qrup üzrə agregasiya (`Groupby Aggregation`) vasitəsilə qonşuluqlar üzrə median qiymətlər, məşğulluq dərəcələri və illik gəlir potensialları (`occupancy_rate * price * 365`) hesablandı.
* **Korrelyasiya Analizi:** Rəylərin sayı (`number_of_reviews`) ilə məşğulluq dərəcəsi arasında əlaqə əmsalı ($r = -0.09$) müəyyən edildi.

## 3. İstifadə Olunan Alətlər
* **Python:** Məlumatların manipulyasiyası, hesablamalar və statistik təhlil üçün `Pandas` və `NumPy`.
* **Vizualizasiya:** Qrafiklərin (bar chart, line chart, boxplot, scatter plot) qurulması üçün `Matplotlib` və `Seaborn`.
* **Mühit:** Kodların icrası və sənədləşmə üçün `Jupyter Notebook`.

## 4. Əsas Tapıntılar (Insights)
* **Gəlir Potensialı:** Ən yüksək median qiymətə sahib olan *Fairmount Park* ($370) illik gəlir lideri deyil; əksinə, illik potensial gəlirdə **South Lake Union** ($28,800) və **Broadway** ($26,520) qonşuluqları zirvədədir.
* **Məşğulluq Sabitliyi:** Şəhər üzrə orta məşğulluq dərəcəsi **32-33%** ətrafındadır və aylıq qiymətlər fevral ayından etibarən ilin sonuna qədər **$105** səviyyəsində tam sabit qalır.
* **Otaq Növü Fərqi:** Bütöv ev tipli elanlar (`Entire home/apt`) orta hesabla **$126** median qiymətə malik olduğu halda, şəxsi otaqlar (`Private room`) **$69** təşkil edir.
* **Rəy və Doluluq Münasibəti:** Rəylərin sayı ilə məşğulluq dərəcəsi arasında əlaqə yoxdur ($r = -0.09$), yəni çoxsaylı rəy avtomatik doluluq qarantiyası deyil.
* **Instant Bookable Təsiri:** Dərhal bron edilə bilən (`t`) elanların məşğulluğu **32.6%**, təsdiq tələb edənlərin (`f`) məşğulluğu isə **33.0%** olmaqla bir-birinə çox yaxındır.

## 5. Biznes Tövsiyələri
* **İnvestisiya Strategiyası:** İnvestorlar təkbaşına gecələmə qiymətinin yüksəkliyinə (*Fairmount Park*) aldanmamalı, yüksək tələbat və balanslı qiymətə sahib *South Lake Union* kimi ərazilərə fokuslanmalıdırlar.
* **Qiymətqoyma Siyasəti:** Bazar mövsümi dalğalanmalardan çox il boyu sabit tələbə malik olduğundan, ev sahibləri qiymətləri tez-tez dəyişmək əvəzinə il boyu sabit qalan **$105** baza qiymət strategiyasını tətbiq etməlidirlər.
* **Kateqoriya Seçimi:** Maksimum gəlir hədəfləyənlər *Entire home/apt* ($126), daha aşağı büdcəli seqmentə yönələnlər isə *Private room* ($69) formatına üstünlük verməlidirlər.
* **Yeni Elanlar Üçün Yanaşma:** Başlanğıcda rəy azlığı qorxulu deyil ($r = -0.09$); yeni ev sahibləri rəy sayından əvvəl düzgün yerləşmə və rəqabətli qiymətqoymaya diqqət yetirməlidirlər.
* **Funksionallıq:** Qonaq təcrübəsini sürətləndirmək və prosesi rahatlaşdırmaq üçün `instant_bookable` funksiyası aktiv saxlanılmalıdır.