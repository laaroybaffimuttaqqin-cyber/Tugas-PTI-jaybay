#tugas
 from datetime import datetime
from zoneinfo import ZoneInfo

# Daftar zona waktu Indonesia dan Dunia
ZONA_WAKTU = {
    "1": ("WIB (Jakarta/Sumatra/Jawa)", "Asia/Jakarta"),
    "2": ("WITA (Bali/Makassar/Kalimantan)", "Asia/Makassar"),
    "3": ("WIT (Papua/Maluku)", "Asia/Jayapura"),
    "4": ("UTC (Waktu Universal)", "UTC"),
    "5": ("Tokyo, Jepang (JST)", "Asia/Tokyo"),
    "6": ("Mekkah, Arab Saudi (AST)", "Asia/Riyadh"),
    "7": ("London, Inggris (GMT/BST)", "Europe/London"),
    "8": ("New York, AS (EST/EDT)", "America/New_York"),
    "9": ("Sydney, Australia (AEST/AEDT)", "Australia/Sydney"),
}


def tampilkan_menu():
    print("\n" + "=" * 38)
    print("   🌍 SIMULASI KONVERSI ZONA WAKTU   ")
    print("=" * 38)
    for key, (nama, _) in ZONA_WAKTU.items():
        print(f" {key}. {nama}")
    print("=" * 38)


def jalankan_konversi():
    tampilkan_menu()

    # 1. Pilih zona waktu asal
    pilih_asal = input("\nPilih nomor zona ASAL (1-9): ").strip()
    if pilih_asal not in ZONA_WAKTU:
        print("❌ Pilihan tidak valid! Silakan coba lagi.")
        return

    nama_asal, tz_asal = ZONA_WAKTU[pilih_asal]

    # 2. Pilih waktu (saat ini atau input manual)
    print("\nMetode Waktu:")
    print(" [1] Gunakan waktu SAAT INI (Real-time)")
    print(" [2] Masukkan waktu MANUAL (Simulasi)")
    mode = input("Pilih metode (1/2): ").strip()

    try:
        if mode == "1":
            waktu_asal = datetime.now(ZoneInfo(tz_asal))
        elif mode == "2":
            tgl_str = input(
                "Masukkan tanggal (YYYY-MM-DD) [Enter = hari ini]: "
            ).strip()
            if not tgl_str:
                tgl_str = datetime.now(ZoneInfo(tz_asal)).strftime("%Y-%m-%d")
            jam_str = input("Masukkan jam (HH:MM, format 24 jam): ").strip()

            dt_naive = datetime.strptime(f"{tgl_str} {jam_str}", "%Y-%m-%d %H:%M")
            waktu_asal = dt_naive.replace(tzinfo=ZoneInfo(tz_asal))
        else:
            print("❌ Metode tidak valid!")
            return
    except ValueError:
        print(
            "❌ Format tanggal/jam salah! Gunakan format YYYY-MM-DD dan HH:MM."
        )
        return

    # 3. Tampilkan hasil konversi ke semua zona waktu
    print("\n" + "-" * 38)
    print(f"📌 Waktu Asal ({nama_asal}):")
    print(f"   {waktu_asal.strftime('%A, %d %b %Y | %H:%M:%S')}")
    print("-" * 38)
    print("🌐 HASIL KONVERSI:")

    for key, (nama_tujuan, tz_tujuan) in ZONA_WAKTU.items():
        waktu_konversi = waktu_asal.astimezone(ZoneInfo(tz_tujuan))
        # Tandai jika berbeda hari dengan waktu asal
        beda_hari = ""
        if waktu_konversi.date() > waktu_asal.date():
            beda_hari = " (+1 Hari)"
        elif waktu_konversi.date() < waktu_asal.date():
            beda_hari = " (-1 Hari)"

        print(f"• {nama_tujuan}")
        print(
            f"  🕒 {waktu_konversi.strftime('%H:%M')} ({waktu_konversi.strftime('%d %b')}){beda_hari}"
        )
    print("-" * 38)


# Loop utama aplikasi
if __name__ == "__main__":
    while True:
        jalankan_konversi()
        ulang = (
            input("\nIngin simulasi lagi? (y/n): ").strip().lower()
        )
        if ulang != "y":
            print("\nTerima kasih telah menggunakan aplikasi ini! 👋")
            break
