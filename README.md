<!-- Container Utama untuk merapikan layout -->
<div align="center">
  <table border="0" cellpadding="0" cellspacing="0" width="100%">
    <tr>
      <!-- ============================================= -->
      <!-- KOLOM KIRI: TEKS & LINK DENGAN ANIMASI FADE-IN -->
      <!-- ============================================= -->
      <td width="55%" valign="top">
        <div style="padding-right: 20px;">
          
          <!-- Judul dengan Animasi Fade-In (0.4 detik) -->
          <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=24&pause=1000&color=F7F7F7&vCenter=true&width=435&lines=Hi+%F0%B1%91%8B%2C+Saya+[Nama+Kamu];Fokus+ke+DX+%26+UX;Membangun+Hal+Luar+Biasa" alt="Typing SVG" />
          
          <!-- Deskripsi dengan Animasi Fade-In (Delay 0.6 detik) -->
          <div style="opacity: 0; animation: fadeIn 1s ease-in-out 0.6s forwards;">
            <p style="font-family: 'Segoe UI', Helvetica, sans-serif; color: #C9D1D9; font-size: 16px; line-height: 1.6;">
              Saya seorang developer yang bersemangat untuk menciptakan pengalaman pengguna yang mulus dan solusi backend yang efisien.
            </p>
          </div>

          <!-- Link Media Sosial/Website dengan Animasi Fade-In (Delay 0.8 detik) -->
          <div style="opacity: 0; animation: fadeIn 1s ease-in-out 0.8s forwards; margin-top: 20px;">
            <a href="https://websitekamu.com" target="_blank">
              <img src="https://img.shields.io/badge/Website-181717?style=for-the-badge&logo=github&logoColor=white" alt="Website" />
            </a>
            <a href="https://x.com/username_kamu" target="_blank" style="margin-left: 5px;">
              <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" />
            </a>
          </div>
        </div>
      </td>

      <!-- ============================================= -->
      <!-- KOLOM KANAN: STATISTIK DENGAN ANIMASI FADE-IN -->
      <!-- ============================================= -->
      <td width="45%" valign="top" align="right">
        <!-- Kotak Statistik dengan Animasi Fade-In (Delay 1.0 detik) dan Tema Modern -->
        <div style="opacity: 0; animation: fadeIn 1s ease-in-out 1.0s forwards;">
          <!-- GANTI USERNAME_KAMU DENGAN USERNAME ASLI KAMU -->
          <img src="https://github-readme-stats.vercel.app/api?username=USERNAME_KAMU&show_icons=true&theme=tokyonight&hide_border=true&bg_color=111111&title_color=BB9AF7&text_color=F7F7F7&icon_color=7AA2F7" alt="GitHub Stats" />
        </div>
      </td>
    </tr>
  </table>

  <!-- Tambahan: Skill Icons dengan Animasi (Delay 1.2 detik) -->
  <div style="opacity: 0; animation: fadeIn 1s ease-in-out 1.2s forwards; margin-top: 40px;">
    <p style="font-family: 'Segoe UI', Helvetica, sans-serif; color: #F7F7F7;"><strong>Tech Stack Utama</strong></p>
    <img src="https://skillicons.dev/icons?i=js,ts,react,nextjs,vue,nuxtjs,python,git" alt="My Skills" />
  </div>
</div>

<!-- DEFINISI ANIMASI FADE-IN (Trik agar berfungsi di README) -->
<style>
  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(10px); /* Efek muncul sedikit dari bawah */
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
