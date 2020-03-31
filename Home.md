# TP Modul 9 Connect to the Internet 

1. Tipe data JSon :
* number = 9.5
* boolean = true
* string = "usa"
* array []
* object {}

2. kriteria memilih library :
* librari yang di approve oleh banyak orang, memiliki github strss yang artinya di rekomendasikan, forks, pengikut, dan komunitas
* librari yang mudah dipahami, memiliki dokumentasi yang jelas, contoh dan uji coba aplikasi
* librari yang kuat/valid, memiliki penyelesaian masalah dan uji coba aplikasi
* librari up to date, support API android terbaru
* librari menghormati privacy, tidak mengakses API yang tidak diperlukan seperti data pribadi

3. perbedaan kedua jenis permission normal dan dangerous, terutama di API level 23 dan yang lebih tinggi :

**Izin Biasa(_Normal Permission_)** mencakup area tempat aplikasi Anda memerlukan data akses atau sumber daya di luar aplikasi, tapi memiliki risiko sangar kecil terhadap privasi pengguna atau operasi dari aplikasi lain. Misalnya, izin untuk menyetel zona waktu adalah izin biasa. Jika sebuah aplikasi mendeklarasikan bahwa aplikasi itu memerlukan izin biasa, sistem secara otomatis akan mengizinkan aplikasi.
**Izin Berbahaya(_Dangerous Permission_)** mencakup area tempat aplikasi meminta data atau sumber daya yang melibatkan informasi pribadi pengguna, atau bisa berdampak terhadap data pengguna yang tersimpan atau terhadap operasi aplikasi lain. Misalnya, kemampuan untuk membaca kontak pengguna adalah izin berbahaya. Jika sebuah aplikasi mendeklarasikan bahwa ia membutuhkan izin berbahaya, pengguna harus memberikan izin secara eksplisit ketika aplikasi dijalankan.

4. fungsi library
* Retrofit digunakan untuk memakai API dengan method sederhana dari java menggunakna interface 
* Moshi digunakan untuk melakukan parse data dari JSON ke java/kotlin object 
* Glide digunakan untuk memuat gambar melalui internet

5. parcelable
`data class MarsProperty(`
		`val id : String,`
		`// used to map img_src from the JSON to imgSrcUrl in our class`
		`@json(name = "img_src") val imgSrcUrl : String,`
		`val type : String,`
		`val price : Double) : Parcelable{`
	`constructor(parcel : Parcel) : this(`
			`parcel.readString(),`
			`parcel.readString(),`
			`parcel.readString(),`
			`parcel.readString()){`
	`}`

	`override fun writeToParcel(parcel : Parcel, flags : Int){`
    	    `parcel.writeString(id)`
    	    `parcel.writeString(imgSrcUrl)`
    	    `parcel.writeString(type)`
    	    `parcel.writeString(price)`
	`}`

        `override fun describeContents(): Int{`
    	    `return 0`
	`}`

	`companion object CREATOR : Parcelable.Creator<MarsProperty>{`
    	    `override fun createFromParcel(parcel : Parcel) : MarsProperty{`
        	`return MarsProperty(parcel)`
    	`}`
    	    `override fun newArray(size : Int): Array<MarsProperty?>{`
        	`return arrayOfNulls(size)`
    	`}`
    `}`
`}`