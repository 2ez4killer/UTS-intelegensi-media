import React, { useState, useMemo } from 'react';
import { Search, MapPin, Phone, Instagram, Linkedin, Info, ShieldAlert, ChevronDown, ChevronUp, User, ArrowRight, Camera, X, Star } from 'lucide-react';

// Data hasil konversi dari CSV + Rating & Galeri
const clinicData = [
  {
    id: 1,
    nama: "Kala Dental Studio",
    logo: "https://doctorjobstoday-id.b-cdn.net/wp-content/uploads/sites/7/2025/06/KALA-Dental-studio.png",
    dokter: "drg. William Suryadjaja",
    kategori: "Spesialis Ortodontik",
    kontak: "0811-9710-6888",
    wilayah: "Jakarta Barat",
    rating: 5,
    instagram: "https://www.instagram.com/kaladentalstudio/",
    linkedin: "https://id.linkedin.com/company/kala-dental-studio",
    alamat: "Sentra Niaga Puri Indah, Jl. Puri Indah Raya No.28 BLOK T1, South Kembangan, Kembangan, West Jakarta City, Jakarta 11610",
    photos: [
      "https://kaladentalstudio.com/wp-content/uploads/2023/10/Asset-4-2-300x192.png",
      "https://s-light.tiket.photos/t/01E25EBZS3W0FY9GTG6C42E1SE/rsfit19201280gsm/events/2023/02/08/d0c96b8e-1260-4171-b121-537b5a3baa9b-1675842546046-4f0ee8c6d7a29fab127cffbe9dde8aca.jpg",
      "https://s-light.tiket.photos/t/01E25EBZS3W0FY9GTG6C42E1SE/rsfit19201280gsm/events/2023/02/08/af29d773-67ee-42f9-97ba-e669d9b746ef-1675842492997-3f47ebfab4c610aae106a82016bdf001.jpg",
      "https://kaladentalstudio.com/wp-content/uploads/2023/10/Asset-1-1.png",
      "https://static.hdmall.id/750x450/webp/system/image_attachments/images/000/054/706/original/shutterstock_1254960484.jpg",
      "https://static.hdmall.id/750x450/webp/system/image_attachments/images/000/025/954/original/Gigi_Tiruan_Lepasan_%28Removable_Denture%29_1_gigi____di_Airis_Dental_Clinic.jpg"
    ]
  },
  {
    id: 2,
    nama: "Audy Dental Puri",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSsCwtvOODSlKv-kW8FJpdfnDkbQwEDjm6Mbg&s",
    dokter: "drg. Nia Nathania M.",
    kategori: "Dokter Gigi Umum",
    kontak: "0811-1220-1875",
    wilayah: "Jakarta Barat",
    rating: 5,
    instagram: "https://www.instagram.com/audydental/",
    linkedin: "https://id.linkedin.com/company/audydentalclinic",
    alamat: "Jl. Sanggrahan No.70, Meruya Utara, Kec. Kembangan, Kota Jakarta Barat, Daerah Khusus Ibukota Jakarta 11620",
    photos: [
      "https://akcdn.detik.net.id/visual/2025/01/26/klinik-audy_169.jpeg?w=700&q=90",
      "https://www.audydental.com/_next/image/?url=https%3A%2F%2Fapiv2.audydental.com%2FUploads%2F2025%2F01%2FKemang_Ruang%20Tunggu.jpeg&w=1920&q=75",
      "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSOi7OoDIXKfatw2o09Hata4o_Us4Pt89KnCg&s",
      "https://harianbisnis.id/wp-content/uploads/2025/12/IMG_20251230_213739_500_x_400_pixel.jpg",
      "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQXG-8YulbWmC2-ueUgrtr0jD92wHsoaJohgQ&s",
      "https://giodentalcare.com/uploads/file/banner-2025-02-20-101119-.jpeg"
    ]
  },
  {
    id: 3,
    nama: "DR.SMILE Meruya",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRZc8ZODyYPT_nwSNsRI0KGe-4lyXT0iVrftQ&s",
    dokter: "Samatha Amelia Putri",
    kategori: "Dental Surgery",
    kontak: "0878-7889-8988",
    wilayah: "Jakarta Barat",
    rating: 4.5,
    instagram: "https://www.instagram.com/drsmileid/",
    linkedin: "https://id.linkedin.com/jobs/view/general-dentist-at-dr-smile-meruya-4124931123",
    alamat: "Blok E8 no. 21B, Jl. Meruya Utara, Meruya Utara, Kec. Kembangan, Kota Jakarta Barat, Daerah Khusus Ibukota Jakarta 11620",
    photos: [
      "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTfLhIqmZvdyU7-KkGL_0yklQmkW7ZUOyXTFQ&s",
      "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTaCHqy0-C6Ihq7wUvti3L7CBr8Bc7KKKvDwA&s",
      "https://drsmile.id/wp-content/uploads/2025/04/23-773x1024.png",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9pvbdX-0__j_-_YpwJDDIEh5R3UJ3yAHjf4XY7jMG9RzJ1fomK_1udehfN_ng6-vb2cHZTSOGDFuwRiRqwKPn_9tcxA60wE-NzUir--vbsxAau6zimohSrbbw9QOeX4UZFxIr1HLT7g56yzv=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9pvwisbsqb_5GeVDfRAhldyl_iNn75SwvVUzNfA3qTR6o1uE7NPzSk8oryTEAZTOAa2R8e83tdItj7pVNd9OGydQ5vl7npEZnOrtvI4puEsG2vfftIM3X6CCckaYj1OCmeVbdpHgpFC-c4Cv=s3824-w3824-h2068-rw"
    ]
  },
  {
    id: 4,
    nama: "Dental Universe",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRwC3omJhflG8OvwcfRKDAZkcE5jJUhrf2AfA&s",
    dokter: "M. Adly Adib",
    kategori: "Specialist",
    kontak: "0811-1919-4423",
    wilayah: "Jakarta Selatan",
    rating: 4.5,
    instagram: "https://www.instagram.com/dentaluniverse/",
    linkedin: "https://id.linkedin.com/company/dental-universe-indonesia",
    alamat: "Jl. Tebet Barat VIII No.7, RT.15/RW.2, Tebet Bar., Kec. Tebet, Kota Jakarta Selatan, Daerah Khusus Ibukota Jakarta 12820",
    photos: [
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9pvlFNsysLad7ZKttl6svR2WlUHvsqZNwCMXG7LrkxaKMpX5fcNuxfrA61v54ta7A3iekvOke4TGpK7x_vyTQ8k6qsdYZul9pwOni92-aOfueHkW9fnyA_XglbkNmxB31ecTT67mH0lZFKw=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9psWPTYmXH7ZmwAOxG4T8OUQkbb1bUkvWkg0UBQWugInpvPcpnq2jB_cYku42Az9I-L8VNPqmCY7JiaTwziSXOmI0CYozQfacOqrLX1ytZZ75knkkGFmqsrSTgoAuwD72_QS0jo=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9ps9kfWPhcvzHqKCVCKrbRXB44L5MaNveU8RPE7O1MSMY7LvUXgbNOVE0I_Tg47rQr2kUrjD9lsGBcsDO4ZR7h7MTrc69Fp8L5XwQdyyH5XOnBBaKDoh8A2IAp5qJjCROaVe3UQ=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9ps9kfWPhcvzHqKCVCKrbRXB44L5MaNveU8RPE7O1MSMY7LvUXgbNOVE0I_Tg47rQr2kUrjD9lsGBcsDO4ZR7h7MTrc69Fp8L5XwQdyyH5XOnBBaKDoh8A2IAp5qJjCROaVe3UQ=s3824-w3824-h2068-rw",
      "https://poltekkes.web.id/wp-content/uploads/2023/11/Dental-Universe-ndonesia.jpg"
    ]
  },
  {
    id: 5,
    nama: "Klinik Azalea",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSU9Es57sttmo8QvLCnMSufmQ0cszPW4ZsErg&s",
    dokter: "Farah Fadilla",
    kategori: "Dokter Gigi Anak",
    kontak: "0821-1199-2636",
    wilayah: "Jakarta Timur",
    rating: 4,
    instagram: "https://www.instagram.com/klinikazalea/",
    linkedin: "https://id.linkedin.com/in/farah-fadilla-alyatina-86b2592b1",
    alamat: "Jl. Baret Biru III No.6, RT.6/RW.3, Kalisari, Kec. Ps. Rebo, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13790",
    photos: [
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9psoSGteT4h4r-SE3hAeFfd4X4ZPV8gOnQampScPVpcbmy8TkqZYsgBz11TZjFBNMQzm0GJY-qNejvlnjJxkE3A_Bt-YJbBMdxCBop3aWDRSyC0X7sNjuUSAeOd_7F1jTPQvRHzUMMyMdU8=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9pveP5B9xfJS7ZbNTkM3E9DMXjEPs24A4he92JPn9b_B1mXUyEQQBu4CVIURi5JjHMdybNw3qD72B_5W_zdMqGo-uTJ1S-nyu_hOgviDRzP7beO1d3dD3wPVRM6S_x7znMR3BC_CbwRGbtE=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/geougc-cs/ABOP9pveP5B9xfJS7ZbNTkM3E9DMXjEPs24A4he92JPn9b_B1mXUyEQQBu4CVIURi5JjHMdybNw3qD72B_5W_zdMqGo-uTJ1S-nyu_hOgviDRzP7beO1d3dD3wPVRM6S_x7znMR3BC_CbwRGbtE=s3824-w3824-h2068-rw",
      "https://lh3.googleusercontent.com/p/AF1QipOtE1ONDMzkkM6A-i21wsQRMTQJK-xfRjWzIryg=s680-w680-h510-rw"
    ]
  },
  {
    id: 6,
    nama: "Estetika Dental",
    logo: "https://estetikadental.com/wp-content/uploads/2026/01/web-app-manifest-512x512-1.png",
    dokter: "drg. Darin Safinaz, Sp. KG",
    kategori: "Konservasi Gigi",
    kontak: "0855-1488-875",
    wilayah: "Jakarta Pusat",
    rating: 4,
    instagram: "https://www.instagram.com/accounts/login/?next=%2Fdentisteam%",
    linkedin: "",
    alamat: "Jalan Cempaka Putih Raya.B4 Jakarta Pusat Kota Jakarta Pusat, DKI, Daerah Khusus Ibukota Jakarta 10510",
    photos: [
      "https://lh3.googleusercontent.com/p/AF1QipOE4ibRqmzEGHt7NheQoWMgDMK6Wp3EJU_30VzO=s680-w680-h510-rw",
      "https://lh3.googleusercontent.com/p/AF1QipNlG8YSTR0v5uQb_4qQCwb5sYbam81INbNfPlWk=s680-w680-h510-rw",
      "https://lh3.googleusercontent.com/p/AF1QipMOfkPumtlzUzwi1RxREGoz6rM7ZxA5NUv1hj8n=s680-w680-h510-rw",
      "https://lh3.googleusercontent.com/gps-cs-s/AHVAwerbvFiSarFNeFopilCcAt6TFf8OEzvNcxCYOZSVbJzx41yHdp0ca-5lUHz7f5wuYk1ujteDKJbBW0MAVCud85rU9quyh3Tx23CR2zr2XyqZ6fTLWYi9_D1IDWytW5Nt4EKBJxm0=s680-w680-h510-rw"
    ]
  },
  {
    id: 7,
    nama: "FDC Dental Clinic",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTlLOQ6dWTj6FYZ0eIO1IwKnWBHkwckNRi-LQ&s",
    dokter: "drg. Sarah Amanda",
    kategori: "Dokter Gigi Umum",
    kontak: "0812-9988-7766",
    wilayah: "Jakarta Utara",
    rating: 3.5,
    instagram: "https://www.instagram.com/fdc.dentalclinic/",
    linkedin: "https://id.linkedin.com/company/fdc-dental-clinic",
    alamat: "Jl. Boulevard Raya Blok RA1 No. 11, Kelapa Gading, Jakarta Utara",
    photos: [
      "https://lh3.googleusercontent.com/gps-cs-s/AHVAweqFwZi1lG-fGdfx9dWhhUKZ39Ehv5qk8i3vmgyIU33t21aLK95M7Ab9d6CGRPgEHIZ-_CgR2gdYs74xV9JlfLHpCRb1YpJY91q9u_lQ79uo78w-lIkGqjByJm6Q90hMeAKOFmC5tA=s680-w680-h510-rw",
      "https://lh3.googleusercontent.com/gps-cs-s/AHVAwerDqLo1RcH7jcSp9Su_cr2DGNi7HGp9KCpob-05mKadZS8WugsCdcQn6_dFsc0f2P64bD2cbHA89g5xs16QRcCrgNZoJfWAyRJMKMg4kyreEyBuEOuyA1OZITVEoa2xDTgbCOGo=s680-w680-h510-rw",
      "https://lh3.googleusercontent.com/gps-cs-s/AHVAwerGXtc0jSj9_8sVPmJx9A-8rxE1F-8-8eAN-RwX6PJytX8kAT_bjh8qkD_mhBmNIdQyCi4am9Pn5Yw4qGgE8yuYmihZnlenyWxttiheRWU1i9S6MCbXLlxV96AMbio9ELedf9tM=s680-w680-h510-rw"
    ]
  },
  {
    id: 8,
    nama: "OMDC Dental Clinic",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRIdrQlo0A2VLwDd3Pwu88KBnazXMyHLOwmzQ&s",
    dokter: "drg. Oktri Manessa",
    kategori: "Spesialis Ortodontik",
    kontak: "0813-1122-3344",
    wilayah: "Jakarta Selatan",
    rating: 3.5,
    instagram: "https://www.instagram.com/omdc_official/",
    linkedin: "https://id.linkedin.com/company/omdc-dental-clinic",
    alamat: "Jl. Warung Buncit Raya No.6, RT.1/RW.5, Kalibata, Pancoran, Jakarta Selatan",
    photos: [
      "https://www.omdc.co.id/uploaded/image_cabang/image_cabang-1745472220-yEC9v.png",
      "https://lh3.googleusercontent.com/p/AF1QipOIwc1BKI73KyyhECtXMS4zUXl52Dfs0DVnNtHy=s680-w680-h510-rw"
    ]
  },
  {
    id: 9,
    nama: "FDC Hasyim Ashari",
    logo: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYJAH4tkB5wdzfsw8S3O2xj4bD9L56L7vihw&s",
    dokter: "drg. Ahmad Syahrul",
    kategori: "Radiologi gigi",
    kontak: "0800-0000-0000",
    wilayah: "Jakarta Pusat",
    rating: 3,
    instagram: "https://www.instagram.com/fdcdentalclinic.official/?hl=en",
    linkedin: "",
    alamat: "Jl. KH. Hasyim Ashari No.42 B, RT.10/RW.7, Petojo Utara, Kecamatan Gambir, Kota Jakarta Pusat, Daerah Khusus Ibukota Jakarta 1013",
    photos: [
      "https://fdcdentalclinic.co.id/_next/image?url=https%3A%2F%2Ffdc-turbo-speed-cache.ibbr.info%2Fpublic-medicaboo%2Fklinik-gigi-hasyim-ashari.jpg&w=3840&q=75",
      "https://i.ytimg.com/vi/iRQpCHFAwQQ/maxresdefault.jpg?sqp=-oaymwEmCIAKENAF8quKqQMa8AEB-AH-CYAC0AWKAgwIABABGEEgZSgzMA8=&rs=AOn4CLBqZ_jynII4jSFjIa45YuvlPJj9eQ"
    ]
  }
];

export default function App() {
  const [searchTerm, setSearchTerm] = useState("");
  const [selectedRegion, setSelectedRegion] = useState("Semua");
  const [showInstructions, setShowInstructions] = useState(false);
  
  const [selectedClinicForPhoto, setSelectedClinicForPhoto] = useState(null);

  const regions = ["Semua", ...new Set(clinicData.map(item => item.wilayah))];

  const filteredData = useMemo(() => {
    return clinicData.filter(item => {
      const matchesSearch = item.nama.toLowerCase().includes(searchTerm.toLowerCase()) || 
                            item.dokter.toLowerCase().includes(searchTerm.toLowerCase());
      const matchesRegion = selectedRegion === "Semua" || item.wilayah === selectedRegion;
      return matchesSearch && matchesRegion;
    });
  }, [searchTerm, selectedRegion]);

  const formatWhatsApp = (phone) => {
    const cleanPhone = phone.replace(/\D/g, '');
    if (cleanPhone.startsWith('0')) {
      return `62${cleanPhone.substring(1)}`;
    }
    return cleanPhone;
  };

  return (
    <div className="min-h-screen bg-[#F8FAFC] font-sans text-slate-800 selection:bg-sky-100 relative">
      <header className="bg-white border-b border-sky-100 sticky top-0 z-10 shadow-sm shadow-sky-100/50">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <img 
              src="https://img.freepik.com/vektor-premium/logo-lokasi-dokter-gigi-dengan-gaya-seni-garis-dan-templat-desain-kartu-nama-gigi-perawatan-lokasi-peta-titik-pin_231513-159.jpg" 
              alt="DentCare Logo" 
              className="h-10 w-10 object-cover rounded-xl border border-sky-100 shadow-sm"
            />
            <h1 className="text-xl md:text-2xl font-bold tracking-tight text-sky-950">
              DentCare Jakarta
            </h1>
          </div>
          <div className="flex items-center gap-2 px-3 py-1.5 bg-sky-50 border border-sky-100 rounded-md text-xs font-medium text-sky-700">
            <ShieldAlert className="h-3.5 w-3.5 text-sky-500" />
            <span className="hidden sm:inline">Internal Agency Use</span>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
        
        {/* Banner Section - Tepat di atas panduan dan etika */}
        <div className="mb-10 overflow-hidden rounded-2xl shadow-lg border border-sky-100 bg-white">
          <img 
            src="https://media.licdn.com/dms/image/v2/D563DAQHmKMymeBrsGw/image-scale_191_1128/image-scale_191_1128/0/1675580604264/kala_dental_studio_cover?e=2147483647&v=beta&t=N2g-l1wJr6T-4X1jShfV34vdOY2SHMb7rscqiRdW8MY" 
            alt="DentCare Jakarta Banner" 
            className="w-full h-auto object-cover"
          />
        </div>

        <div className="mb-8 border-b border-sky-100 pb-4">
          <button 
            onClick={() => setShowInstructions(!showInstructions)}
            className="flex items-center gap-2 text-sm font-medium text-sky-600 hover:text-sky-800 transition-colors"
          >
            {showInstructions ? <ChevronUp className="h-4 w-4" /> : <ChevronDown className="h-4 w-4" />}
            {showInstructions ? "Tutup Panduan & Etika" : "Lihat Panduan & Etika Penggunaan"}
          </button>
          
          {showInstructions && (
            <div className="mt-4 p-5 bg-white border border-sky-100 rounded-xl text-sm text-slate-600 flex flex-col md:flex-row gap-8 shadow-sm shadow-sky-50">
              <div className="flex-1">
                <h4 className="font-semibold text-sky-900 mb-2 flex items-center gap-2">
                  <Info className="h-4 w-4 text-sky-500" /> Cara Penggunaan
                </h4>
                <ul className="list-disc pl-5 space-y-1.5 text-slate-500">
                  <li>Gunakan bilah pencarian untuk mencari nama spesifik.</li>
                  <li>Saring area menggunakan menu tarik-turun (dropdown) wilayah.</li>
                  <li>Gunakan tautan sosial media untuk memverifikasi kredibilitas prospek.</li>
                  <li>Klik tombol kontak untuk memulai komunikasi B2B.</li>
                </ul>
              </div>
              <div className="flex-1">
                 <h4 className="font-semibold text-sky-900 mb-2 flex items-center gap-2">
                  <ShieldAlert className="h-4 w-4 text-sky-500" /> Batasan Etika (Guardrails)
                </h4>
                <p className="text-slate-500 mb-2">
                  Data ini adalah hasil <strong>Public Data Discovery</strong>. Dilarang keras menggunakan kontak ini untuk:
                </p>
                <ul className="list-disc pl-5 space-y-1.5 text-slate-500">
                  <li>Spamming atau penawaran massal otomatis.</li>
                  <li>Mengganggu privasi dokter di luar jam kerja klinik.</li>
                  <li>Mendistribusikan ulang data ini ke pihak ketiga tanpa izin.</li>
                </ul>
              </div>
            </div>
          )}
        </div>

        <div className="flex flex-col md:flex-row gap-3 mb-8">
          <div className="relative flex-grow">
            <div className="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
              <Search className="h-4 w-4 text-sky-400" />
            </div>
            <input
              type="text"
              placeholder="Cari klinik atau nama dokter..."
              className="block w-full pl-10 pr-3 py-2.5 bg-white border border-sky-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-sky-100 focus:border-sky-400 transition-all shadow-sm shadow-sky-50"
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
            />
          </div>
          <div className="relative md:w-64 flex-shrink-0">
             <div className="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
              <MapPin className="h-4 w-4 text-sky-400" />
            </div>
            <select
              className="block w-full pl-10 pr-10 py-2.5 bg-white border border-sky-200 rounded-xl text-sm appearance-none focus:outline-none focus:ring-2 focus:ring-sky-100 focus:border-sky-400 cursor-pointer shadow-sm shadow-sky-50 text-slate-600"
              value={selectedRegion}
              onChange={(e) => setSelectedRegion(e.target.value)}
            >
              {regions.map(region => (
                <option key={region} value={region}>{region}</option>
              ))}
            </select>
            <div className="absolute inset-y-0 right-0 pr-3.5 flex items-center pointer-events-none">
              <ChevronDown className="h-4 w-4 text-sky-400" />
            </div>
          </div>
        </div>

        <div className="mb-6 flex items-center justify-between border-b border-sky-100 pb-2">
          <span className="text-xs font-medium uppercase tracking-wider text-sky-400">
            Daftar Prospek
          </span>
          <span className="text-xs font-medium text-sky-600 bg-sky-50 border border-sky-100 px-2.5 py-1 rounded-md">
            {filteredData.length} Ditemukan
          </span>
        </div>

        {filteredData.length > 0 ? (
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
            {filteredData.map((clinic) => (
              <div key={clinic.id} className="bg-white rounded-2xl border border-sky-100/80 hover:border-sky-300 hover:shadow-[0_8px_30px_rgba(56,189,248,0.08)] transition-all duration-300 flex flex-col group overflow-hidden">
                
                <div className="p-6 flex-grow">
                  <div className="flex items-center gap-3 mb-4">
                    {clinic.logo && (
                      <img 
                        src={clinic.logo} 
                        alt={`${clinic.nama} Logo`} 
                        className="h-12 w-12 object-contain bg-white rounded-lg p-1.5 border border-sky-400 shadow-sm shadow-sky-100" 
                      />
                    )}
                    <div className="flex-grow">
                      <div className="flex items-center justify-between">
                        <h3 className="text-lg font-semibold text-sky-950 leading-tight group-hover:text-sky-600 transition-colors">{clinic.nama}</h3>
                        <div className="flex items-center gap-1 bg-amber-50 px-1.5 py-0.5 rounded-md border border-amber-100 flex-shrink-0">
                          <Star className="h-3 w-3 fill-amber-400 text-amber-400" />
                          <span className="text-[11px] font-bold text-amber-700">{clinic.rating}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                  
                  <div className="space-y-3">
                    <div className="flex flex-wrap gap-2">
                      <span className="inline-flex items-center px-2.5 py-1 rounded-md text-[11px] font-medium bg-sky-50 text-sky-700">
                        {clinic.wilayah}
                      </span>
                      <span className="inline-flex items-center px-2.5 py-1 rounded-md text-[11px] font-medium border border-sky-100 text-slate-500 bg-white">
                        {clinic.kategori}
                      </span>
                    </div>

                    <div className="flex items-center gap-2.5 text-sm pt-2">
                      <div className="h-7 w-7 rounded-full bg-sky-50 flex items-center justify-center border border-sky-100 flex-shrink-0">
                        <User className="h-3.5 w-3.5 text-sky-500" />
                      </div>
                      <span className="font-medium text-slate-700">{clinic.dokter}</span>
                    </div>

                    <div className="flex items-start gap-2.5 text-sm">
                       <div className="h-7 w-7 rounded-full bg-sky-50 flex items-center justify-center border border-sky-100 flex-shrink-0 mt-0.5">
                        <MapPin className="h-3.5 w-3.5 text-sky-500" />
                      </div>
                      <p className="line-clamp-2 leading-relaxed text-xs text-slate-500 mt-1" title={clinic.alamat}>{clinic.alamat}</p>
                    </div>
                  </div>
                </div>

                <div className="px-6 py-4 border-t border-sky-50 flex items-center justify-between bg-sky-50/30">
                  <div className="flex gap-1.5">
                    {clinic.instagram && (
                      <a href={clinic.instagram} target="_blank" rel="noopener noreferrer" className="p-2 text-sky-400 hover:text-sky-600 hover:bg-sky-100 rounded-lg transition-all" title="Instagram">
                        <Instagram className="h-4 w-4" />
                      </a>
                    )}
                    {clinic.linkedin && (
                      <a href={clinic.linkedin} target="_blank" rel="noopener noreferrer" className="p-2 text-sky-400 hover:text-sky-600 hover:bg-sky-100 rounded-lg transition-all" title="LinkedIn">
                        <Linkedin className="h-4 w-4" />
                      </a>
                    )}
                  </div>
                  
                  <div className="flex gap-2">
                    <button 
                      onClick={() => setSelectedClinicForPhoto(clinic)}
                      className="flex items-center gap-1.5 bg-white border border-sky-200 hover:border-sky-400 hover:bg-sky-50 text-sky-700 px-3 py-2 rounded-lg text-xs font-medium transition-all shadow-sm"
                    >
                      <Camera className="h-3.5 w-3.5" />
                      <span>Gambar</span>
                    </button>

                    <a 
                      href={`https://wa.me/${formatWhatsApp(clinic.kontak)}`}
                      target="_blank" 
                      rel="noopener noreferrer"
                      className="flex items-center gap-2 bg-sky-500 hover:bg-sky-600 text-white px-4 py-2 rounded-lg text-xs font-medium transition-colors shadow-sm shadow-sky-200"
                    >
                      <span>Hubungi</span>
                      <ArrowRight className="h-3.5 w-3.5" />
                    </a>
                  </div>

                </div>
              </div>
            ))}
          </div>
        ) : (
          <div className="text-center py-20 bg-white rounded-2xl border border-sky-100 shadow-sm shadow-sky-50">
            <Search className="h-8 w-8 text-sky-200 mx-auto mb-3" />
            <h3 className="text-sm font-medium text-sky-900">Tidak ada data prospek</h3>
            <p className="text-xs text-sky-600 mt-1">Coba gunakan kata kunci atau wilayah lain.</p>
          </div>
        )}
      </main>

      <footer className="border-t border-sky-100 bg-white py-10 mt-auto text-center">
        <div className="max-w-7xl mx-auto px-4">
          <p className="text-xs font-medium text-slate-400 leading-relaxed">
            &copy; 2026 Media Intelligence project. <br className="sm:hidden" />
            Arafat Raihan Alfanny Universitas Indonesia Media Production
          </p>
        </div>
      </footer>

      {selectedClinicForPhoto && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm transition-opacity">
          <div className="bg-white rounded-2xl w-full max-w-4xl max-h-[90vh] flex flex-col shadow-2xl overflow-hidden animate-in fade-in zoom-in-95 duration-200">
            
            <div className="px-6 py-5 border-b border-sky-100 flex items-center justify-between bg-white sticky top-0">
              <div className="flex items-center gap-3">
                <div className="h-10 w-10 rounded-lg bg-sky-50 border border-sky-100 flex items-center justify-center">
                   <Camera className="h-5 w-5 text-sky-500" />
                </div>
                <div>
                  <h3 className="text-lg font-semibold text-sky-950 leading-tight">Galeri & Fasilitas</h3>
                  <p className="text-xs text-slate-500">{selectedClinicForPhoto.nama} • {selectedClinicForPhoto.wilayah}</p>
                </div>
              </div>
              <button
                onClick={() => setSelectedClinicForPhoto(null)}
                className="p-2.5 text-slate-400 hover:text-slate-700 hover:bg-slate-100 rounded-full transition-colors"
                title="Tutup Halaman"
              >
                <X className="h-5 w-5" />
              </button>
            </div>

            <div className="p-6 overflow-y-auto bg-[#F8FAFC] flex-grow">
              <div className="mb-6 p-4 bg-sky-50 border border-sky-100 rounded-xl text-sm text-sky-800 flex gap-3">
                <div className="h-5 w-5 flex-shrink-0 text-sky-500 mt-0.5">
                   <Info className="h-full w-full" />
                </div>
                <p>
                  Halaman ini disiapkan untuk menyimpan dokumentasi visual (foto fasad klinik, ruang tunggu, atau ruang poli) dari prospek <strong>{selectedClinicForPhoto.nama}</strong>. Anda dapat mengunggah atau menempelkan URL gambar di sini di masa mendatang.
                </p>
              </div>

              <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-5">
                {[0, 1, 2, 3, 4, 5].map((index) => {
                  const photoUrl = selectedClinicForPhoto.photos ? selectedClinicForPhoto.photos[index] : null;
                  
                  return photoUrl ? (
                    <div key={index} className="group relative aspect-[4/3] rounded-xl overflow-hidden bg-sky-100 border border-sky-200 shadow-sm cursor-pointer">
                      <img src={photoUrl} alt={`Gambar ${selectedClinicForPhoto.nama} ${index + 1}`} className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300" />
                    </div>
                  ) : (
                    <div key={index} className="group relative aspect-[4/3] bg-white border-2 border-dashed border-sky-200 hover:border-sky-400 rounded-xl flex flex-col items-center justify-center text-sky-300 transition-colors cursor-pointer hover:bg-sky-50/50">
                      <Camera className="h-8 w-8 mb-2 opacity-50 group-hover:opacity-100 group-hover:scale-110 transition-all" />
                      <span className="text-xs font-medium">Gambar {index + 1}</span>
                    </div>
                  );
                })}
              </div>
            </div>

          </div>
        </div>
      )}

    </div>
  );
}
