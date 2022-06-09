Birden çok satırı düzenlemek için kullanılır. [Diğer Componentler](https://github.com/MateReact/matereact.github.io/wiki)

# Layout
Flex tipi layout destekler.

## Flex
Layout kategorisinde Grid Layout işaretlenmelidir. Kolonların her birisi için;

* Width : em/rem biriminden sabit genişlik verilir.
* Minimum Width : em/rem biriminden en az genişlik verilir. Ekran boyutuna göre kolon otomatik genişleyecektir.

# Events
| Event         | Argümanlar    | Açıklama |
| ------------- |:-------------:| -----:|
| onAddNewRow | column, item, index | |
| onValidateRow | rowIndex, item, columns, problems |  |

# Column
## [EditListColumn](EditListColumn) : Veri göstermek için kullanılır. İçine editör bileşen eklenmelidir.