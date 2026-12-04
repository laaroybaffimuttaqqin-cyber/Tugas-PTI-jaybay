from datetime import datetime, time
from zoneinfo import ZoneInfo
import streamlit as st

# Konfigurasi halaman agar pas di layar handphone (centered)
st.set_page_config(
    page_title="Konverter Zona Waktu", page_icon="🌍", layout="centered"
)

# Custom CSS untuk memperbesar tombol dan merapikan tampilan di HP
st.markdown(
    """
    <style>
    .block-container {
        padding-top: 1.5rem;
        padding-bottom: 2rem;
    }
    div[data-testid="stMetricValue"] {
        font-size: 1.6rem;
    }
    </style>
""",
    unsafe_allow_html=True,
)

st.title("🌍 Konverter Zona Waktu")
st.caption("Simulasi zona waktu Indonesia & Dunia (Mobile Friendly)")

# Daftar zona waktu (IANA Timezone Database)
ZONA_WAKTU = {
    "🇮🇩 WIB (Jakarta, Sumatra, Jawa)": "Asia/Jakarta",
    "🇮🇩 WITA (Bali, Makassar, Kalimantan)": "Asia/Makassar",
    "🇮🇩 WIT (Papua, Maluku)": "Asia/Jayapura",
    "🇸🇬 Singapura / Malaysia (SGT)": "Asia/Singapore",
    "🇯🇵 Jepang / Korea (JST/KST)": "Asia/Tokyo",
    "🇸🇦 Arab Saudi (AST)": "Asia/Riyadh",
    "🇬🇧 Inggris / London (GMT/BST)": "Europe/London",
    "🇺🇸 Amerika - New York (EST/EDT)": "America/New_York",
    "🇺🇸 Amerika - Los Angeles (PST/PDT)": "America/Los_Angeles",
    "🇦🇺 Australia - Sydney (AEST/AEDT)": "Australia/Sydney",
}

# --- BAGIAN 1: INPUT WAKTU ---
st.subheader("1. Pilih Waktu Asal")

zona_asal_label = st.selectbox(
    "Zona Waktu Asal:", list(ZONA_WAKTU.keys()), index=0  # Default WIB
)
zona_asal_tz = ZoneInfo(ZONA_WAKTU[zona_asal_label])

# Pilihan mode: Gunakan waktu sekarang atau input manual
mode_waktu = st.radio(
    "Mode Waktu:", ["Waktu Sekarang (Live)", "Atur Manual"], horizontal=True
)

if mode_waktu == "Waktu Sekarang (Live)":
  waktu_asal = datetime.now(zona_asal_tz)
  if st.button("🔄 Refresh Waktu", use_container_width=True):
    st.rerun()
else:
  col1, col2 = st.columns(2)
  with col1:
    tanggal_input = st.date_input("Tanggal:", datetime.now(zona_asal_tz).date())
  with col2:
    waktu_input = st.time_input(
        "Jam:", datetime.now(zona_asal_tz).time().replace(second=0, microsecond=0)
    )
  # Gabungkan tanggal & jam menjadi objek datetime dengan zona waktu asal
  waktu_asal = datetime.combine(tanggal_input, waktu_input).replace(
      tzinfo=zona_asal_tz
  )

st.info(f"**Waktu Acuan:** {waktu_asal.strftime('%d %b %Y, %H:%M')} ({zona_asal_label.split()[1]})")

st.divider()

# --- BAGIAN 2: HASIL KONVERSI INDONESIA ---
st.subheader("2. Waktu di Indonesia")

indo_zones = [
    ("WIB", "Asia/Jakarta"),
    ("WITA", "Asia/Makassar"),
    ("WIT", "Asia/Jayapura"),
]

# Menggunakan 3 kolom agar sejajar rapi di HP
cols_indo = st.columns(3)
for idx, (singkatan, tz_str) in enumerate(indo_zones):
  waktu_konversi = waktu_asal.astimezone(ZoneInfo(tz_str))
  with cols_indo[idx]:
    st.metric(
        label=singkatan,
        value=waktu_konversi.strftime("%H:%M"),
        delta=waktu_konversi.strftime("%d %b"),
        delta_color="off",
    )

st.divider()

# --- BAGIAN 3: HASIL KONVERSI DUNIA ---
st.subheader("3. Waktu Dunia Lainnya")

zona_dunia_pilihan = st.multiselect(
    "Pilih negara/kota tujuan:",
    [k for k in ZONA_WAKTU.keys() if "🇮🇩" not in k],
    default=[
        "🇸🇦 Arab Saudi (AST)",
        "🇯🇵 Jepang / Korea (JST/KST)",
        "🇬🇧 Inggris / London (GMT/BST)",
        "🇺🇸 Amerika - New York (EST/EDT)",
    ],
)

for label in zona_dunia_pilihan:
  tz_tujuan = ZoneInfo(ZONA_WAKTU[label])
  waktu_tujuan = waktu_asal.astimezone(tz_tujuan)

  # Hitung selisih jam dengan zona asal
  selisih_detik = (
      waktu_tujuan.utcoffset().total_seconds()
      - waktu_asal.utcoffset().total_seconds()
  )
  selisih_jam = selisih_detik / 3600
  tanda = "+" if selisih_jam >= 0 else ""

  with st.container(border=True):
    c1, c2 = st.columns([2, 1])
    with c1:
      st.markdown(f"**{label}**")
      st.caption(
          f"{waktu_tujuan.strftime('%A, %d %b %Y')} • Selisih: {tanda}{selisih_jam:g} jam"
      )
    with c2:
      st.markdown(
          f"<h2 style='text-align: right; margin: 0;'>{waktu_tujuan.strftime('%H:%M')}</h2>",
          unsafe_allow_html=True,
      )
