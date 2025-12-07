# Praktikum-7

class DaftarNilaiMahasiswa:
    """Class untuk mengelola daftar nilai mahasiswa."""

    def __init__(self):
        # Struktur data untuk menyimpan nilai:
        # self.data_nilai = [
        #     {"nama": "Nama A", "nim": "123", "nilai": 85},
        #     ...
        # ]
        self.data_nilai = []

    def tambah(self, nama, nim, nilai):
        """Menambah data nilai mahasiswa baru."""
        # Cek apakah nama/nim sudah ada
        if any(d['nim'] == nim for d in self.data_nilai):
            print(f"\n❌ Gagal: NIM {nim} sudah terdaftar.")
            return

        try:
            nilai = int(nilai)
            if not (0 <= nilai <= 100):
                 print(f"\n❌ Gagal: Nilai harus antara 0 dan 100.")
                 return
        except ValueError:
            print(f"\n❌ Gagal: Nilai harus berupa angka.")
            return
            
        data_baru = {"nama": nama, "nim": nim, "nilai": nilai}
        self.data_nilai.append(data_baru)
        print(f"\n✅ Berhasil: Data nilai {nama} ({nim}) telah ditambahkan.")

    def tampilkan(self):
        """Menampilkan seluruh data nilai mahasiswa."""
        if not self.data_nilai:
            print("\nℹ️ Daftar nilai mahasiswa kosong.")
            return

        print("\n=== DAFTAR NILAI MAHASISWA ===")
        print("---------------------------------")
        print("| No. | Nama         | NIM    | Nilai |")
        print("---------------------------------")
        
        # Urutkan berdasarkan nama
        data_terurut = sorted(self.data_nilai, key=lambda x: x['nama'])
        
        for i, data in enumerate(data_terurut, 1):
            print(f"| {i:<3} | {data['nama']:<12} | {data['nim']:<6} | {data['nilai']:<5} |")
        print("---------------------------------")

    def hapus(self, nama):
        """Menghapus data berdasarkan nama mahasiswa."""
        data_awal = len(self.data_nilai)
        # Filter list: hanya simpan data yang namanya TIDAK sama dengan input
        self.data_nilai = [
            d for d in self.data_nilai if d['nama'].lower() != nama.lower()
        ]
        data_akhir = len(self.data_nilai)

        if data_akhir < data_awal:
            print(f"\n✅ Berhasil: Data nilai atas nama '{nama}' telah dihapus.")
        else:
            print(f"\n❌ Gagal: Data nilai atas nama '{nama}' tidak ditemukan.")

    def ubah(self, nama):
        """Mengubah data (NIM dan Nilai) berdasarkan nama mahasiswa."""
        
        # Cari data berdasarkan nama
        data_ditemukan = [
            d for d in self.data_nilai if d['nama'].lower() == nama.lower()
        ]

        if not data_ditemukan:
            print(f"\n❌ Gagal: Data nilai atas nama '{nama}' tidak ditemukan.")
            return

        # Asumsi nama unik. Jika ada duplikasi, hanya yang pertama diubah.
        data_lama = data_ditemukan[0]
        
        print(f"\n--- Ubah Data untuk {data_lama['nama']} ---")
        print(f"NIM saat ini: {data_lama['nim']}, Nilai saat ini: {data_lama['nilai']}")

        # Input NIM baru (boleh kosong, jika kosong berarti tidak diubah)
        nim_baru = input("Masukkan NIM baru (kosongkan jika tidak diubah): ").strip()
        if nim_baru:
            # Cek duplikasi NIM baru
            if any(d['nim'] == nim_baru and d is not data_lama for d in self.data_nilai):
                print(f"\n❌ Gagal ubah: NIM {nim_baru} sudah terdaftar pada mahasiswa lain.")
                return
            data_lama['nim'] = nim_baru

        # Input Nilai baru
        nilai_input = input("Masukkan Nilai baru (kosongkan jika tidak diubah): ").strip()
        if nilai_input:
            try:
                nilai_baru = int(nilai_input)
                if not (0 <= nilai_baru <= 100):
                    print(f"\n❌ Gagal ubah: Nilai harus antara 0 dan 100.")
                    return
                data_lama['nilai'] = nilai_baru
            except ValueError:
                print(f"\n❌ Gagal ubah: Nilai harus berupa angka.")
                return

        print(f"\n✅ Berhasil: Data nilai {data_lama['nama']} telah diubah.")

# --- Implementasi Menu Utama ---

def main_menu():
    """Menampilkan menu dan memproses pilihan pengguna."""
    daftar = DaftarNilaiMahasiswa()
    
    while True:
        print("\n===============================")
        print("  SISTEM MANAJEMEN NILAI (OOP) ")
        print("===============================")
        print("1. Tambah Data Nilai")
        print("2. Tampilkan Data Nilai")
        print("3. Hapus Data Nilai (berdasarkan Nama)")
        print("4. Ubah Data Nilai (berdasarkan Nama)")
        print("5. Keluar")
        print("-------------------------------")
        
        pilihan = input("Pilih Menu (1-5): ").strip()

        if pilihan == '1':
            nama = input("Nama Mahasiswa: ").strip()
            nim = input("NIM Mahasiswa: ").strip()
            nilai = input("Nilai Akhir: ").strip()
            if nama and nim and nilai:
                daftar.tambah(nama, nim, nilai)
            else:
                 print("\n⚠️ Input tidak boleh kosong.")
        
        elif pilihan == '2':
            daftar.tampilkan()
        
        elif pilihan == '3':
            nama = input("Masukkan Nama Mahasiswa yang akan dihapus: ").strip()
            if nama:
                daftar.hapus(nama)
            else:
                print("\n⚠️ Nama tidak boleh kosong.")
        
        elif pilihan == '4':
            nama = input("Masukkan Nama Mahasiswa yang datanya akan diubah: ").strip()
            if nama:
                daftar.ubah(nama)
            else:
                print("\n⚠️ Nama tidak boleh kosong.")

        elif pilihan == '5':
            print("\n👋 Program Selesai. Terima kasih!")
            break
        
        else:
            print("\n❌ Pilihan tidak valid. Silakan coba lagi.")

if __name__ == "__main__":
    main_menu()

 1. Penjelasan Program
Program ini adalah sebuah sistem manajemen sederhana untuk mengelola daftar nilai mahasiswa menggunakan konsep Object-Oriented Programming (OOP) dalam bahasa Python. Data mahasiswa (Nama, NIM, Nilai) dikelola di dalam sebuah class bernama DaftarNilaiMahasiswa

2. Diagram Class
Diagram Class ini menunjukkan struktur dari class utama DaftarNilaiMahasiswa beserta atribut dan method yang dimilikinya, sesuai dengan implementasi OOP pada program.
Struktur Class DaftarNilaiMahasiswa
Bagian,Deskripsi
Atribut,-data_nilai: List<Dict>: Menyimpan seluruh data nilai mahasiswa. Atribut ini bersifat private secara konvensi (ditandai dengan -) karena hanya diakses/dimodifikasi melalui method di dalam class.
Konstruktor,+__init__(): Membuat objek baru dan menginisialisasi data_nilai sebagai list kosong.
Metode,"
  +tambah(nama, nim, nilai): Menambahkan record data mahasiswa baru ke data_nilai."
  +tampilkan(): Mencetak semua record data yang tersimpan.
  +hapus(nama): Menghapus record berdasarkan nama yang diinput.
  +ubah(nama): Mengubah nilai NIM dan Nilai berdasarkan nama.

   3. Flowchart Program Utama
Flowchart ini menggambarkan alur kerja utama dari fungsi main_menu() yang menangani interaksi pengguna dan pemanggilan method dari class DaftarNilaiMahasiswa.
Deskripsi Alur (Flow)
Start: Program dimulai.

Inisialisasi: Membuat instance dari class DaftarNilaiMahasiswa.

Menu Loop: Program masuk ke perulangan (loop) untuk menampilkan menu utama.

Input Pilihan: Pengguna diminta memasukkan pilihan (1-5).

Decision: Pilihan diuji:

Pilihan 1 (Tambah): Meminta input Nama, NIM, dan Nilai, lalu memanggil method tambah().

Pilihan 2 (Tampilkan): Memanggil method tampilkan().

Pilihan 3 (Hapus): Meminta input Nama, lalu memanggil method hapus().

Pilihan 4 (Ubah): Meminta input Nama, lalu memanggil method ubah().

Pilihan 5 (Keluar): Keluar dari perulangan.

Lainnya: Menampilkan pesan error dan kembali ke Menu.

End: Program berhenti.
