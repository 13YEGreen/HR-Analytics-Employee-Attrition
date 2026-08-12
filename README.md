IBM HR Analytics: İşçi Axınının Analizi (Employee Attrition)

Bu layihədə IBM HR Analytics məlumat bazasından istifadə edilərək şirkətdəki işçi axınının kökündə duran əsas səbəblər tədqiq edilmişdir. Layihə çərçivəsində datanın təmizlənməsi, manipulyasiyası və vizuallaşdırması icra olunmuşdur.

İstifadə Olunan Texnologiyalar:
1. Proqramlaşdırma dili - Python;
2. Data manipulyasiyası - Pandas, NumPy;
3. Data vizuallaşdırılması - Seaborn, Matplotlib. 

Əsas biznes nəticələri:

1. Əlavə iş saatları (OverTime) faktoru:
     1.1. Əlavə işə qalan çalışanların işdən çıxma faizi 30.5% təşkil edir;
     1.2. Əlavə işə qalmayanlarda isə bu göstərici cəmi 10.4%-dir.
Not: Əlavə iş saatları işçilərdə tükənməyə (burnout) səbəb olur və işdənçıxma ehtimalını 3 dəfə artırır.

2. Vəzifələr üzrə işçi axını:
     2.1. Şirkətdə ən yüksək işçi itkisi Sales Representative (Satış Nümayəndələri) vəzifəsində müşahidə olunur. Bu vəzifədəki axının əsas səbəbləri gəlir qeyri-stabilliyi və yüksək hədəflərin yaratdığı stress faktorlarıdır.

3. Maaş və yaş korrelyasiyası:
     3.1. Aşağı maaş risqi -  Boxplot analizində görünür ki, işdən çıxanların (Yes) median maaşı (~$3,200), şirkətdə qalanların median maaşından (~$5,200) xeyli aşağıdır;
     3.2. Gənc kütlə -  Reqressiya (Regplot) analizində göründüyü kimi, aşağı maaş alan kütlə əsasən 18-30 yaş aralığındakı gənc işçilərdir.
Not: Şirkətdə ən böyük işçi axını risqi gənc və başlanğıc səviyyəli (entry-level) mütəxəssislərdədir. Onları şirkətdə saxlamaq üçün çevik karyera və maaş artımı modelləri tətbiq edilməlidir.
