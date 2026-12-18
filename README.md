# Netflix Top 10 Təhlili

Netflix-in gündəlik Top 10 siyahısı datasının Python ilə təhlili.

## Data
- 7100 sətir, 710 gün (1 aprel 2020 - mart 2022)
- Mənbə: Handex Təhsil Mərkəzinin kursu çərçivəsində verilmiş data
  
## Nə edilib
- Data təmizləmə (tarix tipləri, boş dəyərlər)
- Məzmun tipi, ay və rüb üzrə təhlil
- Exclusive və digər məzmunun müqayisəsi (orta, median)
- Yayım tarixi ilə izləmə göstəricisi arasında korrelyasiya
- 4 qrafikli dashboard

## Əsas tapıntılar
- Cocomelon 710 günün 428-ində Top 10-da olub və nəticələri yanıldıcı edir
- Cocomelon çıxarıldıqda exclusive məzmunun orta göstəricisi daha yüksək çıxır (88.7 vs 74.1)
- Yayım tarixi ilə izləmə göstəricisi arasında praktiki olaraq əlaqə yoxdur (r ≈ -0.04)

## Alətlər
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook
