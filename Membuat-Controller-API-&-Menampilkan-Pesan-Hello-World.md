## Membuat Controller
Kita akan membuat sebuah controller API CRUD sederhana sebagai berikut

<img width="894" alt="Screen Shot 2022-12-31 at 08 13 22" src="https://user-images.githubusercontent.com/98740335/210120694-d5a1d1b9-07fb-4687-a2b9-7833fb2feefa.png">

Kemudian buat package dengan nama controller

<img width="894" alt="Screen Shot 2022-12-31 at 08 13 57" src="https://user-images.githubusercontent.com/98740335/210120700-d7ff2a91-5864-4bd3-b61e-840ec6f702e5.png">

Selanjutnya buat class controllernya juga dengan nama HelloController.java

<img width="894" alt="Screen Shot 2022-12-31 at 08 15 32" src="https://user-images.githubusercontent.com/98740335/210120730-1b25ef85-fe95-45f6-a44c-4d0f87b8d100.png">

Pilih class

<img width="894" alt="Screen Shot 2022-12-31 at 08 15 47" src="https://user-images.githubusercontent.com/98740335/210120738-99af1025-96f7-49d2-8a18-ce5e7f0c60dc.png">

Jika sudah tekan Enter

## Menampilkan Pesan Hello World Pertama
Pertama kita akan membuat fungsi sebagai berikut

```java
@GetMapping(path = "/hello")
public String hello() {
    return "Hello World";
}
```

dan berikut tampilannya

<img width="894" alt="Screen Shot 2022-12-31 at 08 25 16" src="https://user-images.githubusercontent.com/98740335/210120908-c9dbe546-3b52-4813-baf3-b5f32f94ba93.png">

kemudian jalankan ulang 

<img width="894" alt="Screen Shot 2022-12-31 at 08 20 00" src="https://user-images.githubusercontent.com/98740335/210120817-6f575b3a-2b02-410a-a562-2bce46f4616f.png">

kemudian re-Run 

<img width="894" alt="Screen Shot 2022-12-31 at 08 26 20" src="https://user-images.githubusercontent.com/98740335/210120926-6c2f5854-cda9-4774-b846-ca7ff23e8917.png">

berikut kita akses fungsi yang sudah kita buat tadi seperti berikut

<img width="894" alt="Screen Shot 2022-12-31 at 08 23 58" src="https://user-images.githubusercontent.com/98740335/210120888-91e2bd1e-992b-4950-9728-8aab197b8295.png">
