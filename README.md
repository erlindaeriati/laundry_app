# Katalog Buku Pribadi

# Cara menjalankan 
1. Buka Folder Katalog_Buku
2. ketik "flutter pub get" untuk menginstal library yang akan dijalankan
3. buka emulator mobile dari Android studio atau x-code atau juga bisa dari chrome
4. ketik "flutter run" untuk menjalankan Aplikasi

# Pertanyaan 
1. Bagaimana Kamu Menyusun Urutan Prioritas Buku ? 
2. Apa Tantangan dalam mengelola Navigasi detail buku ?
3. State Management apa yang anda gunakan dalam aplikasi ini ? 
4. Widget apa saja yang anda gunakan ? 

Jawab : 
1. Saya menyusun prioritas berdasarkan tingkat kepentingan. Buku dengan prioritas Tinggi saya letakkan paling atas karena dianggap paling penting atau mendesak untuk dibaca. Setelah itu, baru diikuti buku dengan prioritas Sedang, lalu terakhir buku dengan prioritas Rendah. Logika ini saya terapkan langsung di kode dengan memberikan nilai numerik untuk tiap kategori prioritas, lalu mengurutkan daftar buku berdasarkan nilai tersebut.

2. Tantangan nya saat menampilkan nama, judul dan sebagainya yang sudah ditambah oleh saya

3. Dalam aplikasi ini saya menggunakan state management bawaan Flutter, yaitu setState() untuk mengelola perubahan data. Misalnya ketika menambahkan, menghapus, atau memperbarui data buku, saya memanggil setState() agar UI ter-refresh sesuai data terbaru.

4. Widget di DaftarBukuPage : 
→ Scaffold
→ AppBar
→ Text
→ Center
→ ListView.builder
→ Dismissible
→ Container
→ Card
→ ListTile
→ Icon
→ FloatingActionButton
→ EdgeInsets
→ BoxDecoration

Widget di DetailBukuPage
→ Scaffold
→ AppBar
→ Text
→ Center
→ CircularProgressIndicator
→ Padding
→ Column
→ SizedBox
→ Row
→ Container
→ BoxDecoration
→ ElevatedButton.icon
→ Icon
→ AlertDialog
→ TextButton
→ EdgeInsets

Widget di TambahBukuPage
→ Scaffold + AppBar
→ Padding
→ Form 
→ ListView 
→ TextFormField 
→ DropdownButtonFormField 
→ Row 
→ Expanded 
→ IconButton 
→ ElevatedButton 
→ CircularProgressIndicator 
→ DatePicker
→ TimePicker