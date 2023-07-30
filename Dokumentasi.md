# Project: Courier Backend
Ini adalah collection untuk contoh proyek Courier Backend. Adapun repository proyek terdapat pada [https://github.com/fanajib5/courier-backend]().

- Pertama, atur `APP_URL` pada menu **Variables** dan sesuaikan dengan URL anda. Misalkan `http://127.0.0.1:8000` atau `http://localhost:8000`.
- Selanjutnya, API bisa dicoba untuk dijalankan :D
    

Field pada item courier antara lain

| **Field** | **Deskripsi** |
| --- | --- |
| `id` | id courier |
| `name` | nama lengkap courier |
| `dob` | anggal lahir courier |
| `phone` | nomor ponsel courier |
| `status` | status courier dengan format `enum('Active', 'Deactived)` |
| `level` | level courier |
| `branch_id` | id branch tempat courier |
| `created_at` | waktu atau timestamp saat item courier dibuat |
| `updated_at` | waktu atau timestamp saat item courier terakhir diperbarui |

Sedangkan detail response dari API-nya adalah,

| **Status Code** | **Deskripsi** |
| --- | --- |
| `200 OK` | Request berhasil. |
| `201 Created` | Metode POST berhasil membuat item/sumber daya baru. |
| `400 Bad Request` | `INVALID_REQUEST`. Permintaan tidak tersusun dengan baik, salah secara sintaksis, atau melanggar skema.  <br>Contoh penyebabnya adalah query parameter bernilai `null`. |
| `404 Not Found` | `RESOURCE_NOT_FOUND`. Item/ sumber daya yang ditentukan tidak ada.  <br>Contohnya adalah item courier yang sudah terhapus atau salah dalam memasukkan `id` courier. |
| `422 Unprocessable Entity` | `UNPROCESSABLE_ENTITY`. API tidak dapat menyelesaikan tindakan yang diminta, atau tindakan permintaan salah secara semantik atau gagal validasi bisnis.  <br>Contohnya adalah `pageSize=XY` karena salah tipe data query parameter. |

.

Adapun contoh response API yang dikembalikan sebagai berikut,

``` json
{
    "response_code": 200,
    "message": "OK",
    "data": {
        "id": 2,
        "email": "lantar.gunarto@example.org",
        "name": "Lalita Vera Anggraini",
        "DOB": "1982-05-21",
        "phone": "(+62) 311 5309 540",
        "status": "Active",
        "DOJ": "1995-12-27",
        "level": 1,
        "branch_id": 14,
        "created_at": "2023-07-29T07:49:43.000000Z",
        "updated_at": "2023-07-29T17:16:37.000000Z"
    }
}

 ```

_._

_Nb: sumber referensi adalah_ [<i>Dokumentasi Paypal</i>]() _yang disesuaikan dengan pengeteahuan pembuat._

## End-point: Get all couriers data
Endpoint `/api/couriers/{id}` akan mengembalikan seluruh data pada table 'couriers' dan secara default akan mengurutkan naik (Ascending) pada kolom 'name'. Endpoint mempunyai beberapa parameter seperti `level`, `pageSize`, `search`, dan `sort`.

Adapun detail Query Parameter yang digunakan antara lain,

| **Parameter** | **Tipe** | **Deskripsi** |
| --- | --- | --- |
| `level` | integer | `level=[int,int,...]` untuk filter data courier dengan level yang diinginkan.  <br>Contohnya, `level=1,2`. |
| `pageSize` | integer | `pageSize=[int]` untuk mengaktifkan pagination pada luarannya.  <br>Contohnya `pageSize=5`. |
| `search` | string | `search=[nama courier]` untuk mencari nama courier yang diinginkan.  <br>Contohnya `search=faiq najib` atau `search=faiq+najib`. |
| `sort` | string | Sort bisa dilakukan berdasarkan field `DOJ`.  <br>Contohnya, `sort=-DOJ` atau `sort=-dateofjoined` untuk penyortiran data courier secara menurun (Descending / `DESC`). Sedangkan `sort=DOJ` atau `sort=dateofjoined` adalah penyortiran data secara naik (Ascending / `ASC`). |
### Method: GET
>```
>{{APP_URL}}/api/couriers
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Query Params

|Param|value|
|---|---|
|level|1,2|
|pageSize|5|
|search|Kenari+Nugroho|
|sort|-DOJ|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get one courier item
Endpoint `/api/couriers/{id}` akan mengembalikan sebuah item courier pada table 'couriers' berdasarkan 'ID' yang dimasukkan.
### Method: GET
>```
>{{APP_URL}}/api/couriers/2
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a courier item
Endpoint `/api/couriers` akan membuat item courier yang baru dengan konten data kurir ada di dalam `Body` dalam format JSON.

Adapun terdapat beberapa aturan validasi yang diterapkan pada endpoint ini adalah

| **Variabel** | **Validasi** |
| --- | --- |
| `name` | `required` atau field harus diisi;  <br>bertipe data `string`; `regex:/^[a-zA-Z\pL\s\-\,\.]+$/u` adalah hanya alphabetic, spasi, dash, koma, dan titik yang akan diterima;  <br>`max:255` adalah panjang data maksimalnya. |
| `email` | `required` atau field harus diisi; data mempunyai format `email`;  <br>`unique:couriers,email` adalah data tersebut harus unik dibandingkan data lainnya dari field email pada tabel couriers;  <br>`max:255` adalah panjang data maksimalnya. |
| `DOB` | `required` atau field harus diisi;  <br>data mempunyai format `date_format:Y-m-d`. |
| `phone` | `required` atau field harus diisi;  <br>`max:20` adalah panjang data maksimalnya. |
| `status` | `required` atau field harus diisi;  <br>hanya meloloskan data yang sesuai dengan `Rule::in(['Active', 'Disabled'])`. |
| `DOJ` | `required` atau field harus diisi;  <br>data mempunyai format `date_format:Y-m-d`. |
| `level` | `required` atau field harus diisi;  <br>data harus berformat numeric dengan jangkauan `digits_between:1,5'`. |
| `branch_id` | `required` atau field harus diisi;  <br>data harus berformat `numeric`. |

.

Contoh data courier yang akan dibuat seperti di bawah.
### Method: POST
>```
>{{APP_URL}}/api/couriers
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Body (**raw**)

```json
{
    "name": "Budi Tanpo Hutang",
    "email": "hutang_tanpo@budi.id",
    "DOB": "1997-08-08",
    "phone": "080000056709",
    "status": "Active",
    "DOJ": "2023-03-04",
    "level": "1",
    "branch_id": "2"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Update courier item
Endpoint `/api/couriers/{id}` akan memperbarui atau meng-update data pada item courier dengan `ID` yang cocok. Terdapat beberapa validasi yang diterapkan pada masing-masing field seperti

| **Variabel** | **Validasi** |
| --- | --- |
| `name` | Bertipe data `string`;  <br>`regex:/^[a-zA-Z\pL\s\-\,\.]+$/u` adalah hanya alphabetic, spasi, dash, koma, dan titik yang akan diterima; `max:255` adalah panjang data maksimalnya. |
| `email` | Data mempunyai format `email`;  <br>`unique:couriers,email` adalah data tersebut harus unik dibandingkan data lainnya dari field email pada tabel couriers;  <br>`max:255` adalah panjang data maksimalnya. |
| `DOB` | Data mempunyai format `date_format:Y-m-d`. |
| `phone` | `max:20` adalah panjang data maksimalnya. |
| `status` | Data yang lolos hanya yang sesuai dengan `Rule::in(['Active', 'Disabled'])`. |
| `DOJ` | Data mempunyai format `date_format:Y-m-d`. |
| `level` | Data harus berformat numeric dengan jangkauan `digits_between:1,5'`. |
| `branch_id` | Data harus berformat `numeric`. |

.

Contoh data courier yang akan diperbarui seperti di bawah.
### Method: PUT
>```
>{{APP_URL}}/api/couriers/52
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Body (**raw**)

```json
{
    "name": "Budi Tanpo Hutang",
    "email": "hutangku_tanpo@budi.id", /* email yang di-update harus unik/berbeda */
    "DOB": "1997-07-07",
    "phone": "080000567090",
    "status": "Deactived",
    "DOJ": "2023-04-05",
    "level": "2",
    "branch_id": "1"
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete a courier item
Endpoint `/api/couriers/{id}` akan menghapus item courier dengan `ID` yang cocok.
### Method: DELETE
>```
>{{APP_URL}}/api/couriers/119
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|



⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
_________________________________________________
Powered By: [postman-to-markdown](https://github.com/bautistaj/postman-to-markdown/)
