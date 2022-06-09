Birden çok satırı düzenlemek için kullanılır. [Diğer Componentler](https://github.com/MateReact/matereact.github.io/wiki)

# Layout
Flex tipi layout destekler.

## Flex
Layout kategorisinde Grid Layout işaretlenmelidir. Kolonların her birisi için;

* Width : em/rem biriminden sabit genişlik verilir.
* Minimum Width : em/rem biriminden en az genişlik verilir. Ekran boyutuna göre kolon otomatik genişleyecektir.

# Events
| Event         | Argümanlar    | Açıklama | Örnek |
| ------------- |:-------------:|:-------------:| -----:|
| onAddNewRow | column, item, index | Yeni bir satır eklendiğinde tetiklenir. | |
| onValidateRow | rowIndex, item, columns, problems | Satır verilerinin doğruluğunu kontrol etmek için tetiklenir. | `        if (item.stopajOrani != undefined && item.stopajOrani != 0) {
            if (item.stopajKodu == undefined || item.stopajKodu == "") {
                problems["egclStopajKodu"] = { result: "error", rule: "required", message: "Stopaj orani girilen satırda Stopaj Kodu seçmek zorunludur" };
            }
        }` |

# Column
## [EditListColumn](EditListColumn) : Veri göstermek için kullanılır. İçine editör bileşen eklenmelidir.