# Telescript
Telescript merupakan sebuah library yang digunakan untuk membuat bot telegram menggunakan google apps script

## Pemasangan
Library ID : `M3c3u3xaMc22c3pIci_56Up4y4gu6II2O`

- Resource -> Libraries
- Masukan ID Library ke box -> Add

![Add Library](https://i.ibb.co/4N5DPxs/AddLib.png)

- Kemudian pilih versi Library terbaru -> Save

![Add Version Lib](https://i.ibb.co/HTws2zz/AddLib2.png)

- Selesai

## Contoh

```javascript
// Main.gs
const tg =  new Telescript.register('TOKEN_MU');

function getMe() {
  console.log(tg.getMe());
}
```
