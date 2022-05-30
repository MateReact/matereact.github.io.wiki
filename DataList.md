Tablo veya Sorgu sonucu elde edilen verileri kullanıcıya göstermek için kullanılmaktadır. [Diğer Componentler](https://github.com/MateReact/matereact.github.io/wiki)

# Layout 
Bootstrap ve Flex tipi layout destekler.

## Bootstrap
DataListColumn larda XS,Sm,MD,LG,XL alanları kullanılır. Kolonların; bu sayfa görünümündeki pay değerleri toplamda 12 olmalıdır. Ör: XS grubu için 6+6, MD Grubu için 3,3,3,3 gibi.

## Flex
Layout kategorisinde `Grid Layout` işaretlenmelidir. Kolonların her birisi için;
* `Width` : em/rem biriminden sabit genişlik verilir.
* `Minimum Width` : em/rem biriminden en az genişlik verilir. Ekran boyutuna göre kolon otomatik genişleyecektir.

# Column
## [DataListTextColumn](DataListTextColumn) : Text/String veri göstermek için kullanılır.