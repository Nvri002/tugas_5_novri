<script setup>
import "./assets/style.css"

const name = "Novri Ferdiansyah"
const nim = "12450111832"

const projects = [
  {
    title: "Website Vue Pertama",
    desc: "Membuat website sederhana menggunakan Vue.js"
  },
  {
    title: "Static Profile Web",
    desc: "Website profil menggunakan Vue Framework"
  },
  {
    title: "Frontend UI Practice",
    desc: "Membuat tampilan modern menggunakan CSS"
  }
]
</script>

<template>
  <div class="background">

    <div class="card">

      <!-- FOTO PROFIL -->
      <img 
        src="https://scontent-sin11-1.cdninstagram.com/v/t1.15752-9/656934482_1656794225327534_3390050696678535740_n.jpg?stp=dst-jpg_e15_tt6&_nc_cat=104&ccb=7-5&_nc_sid=fc17b8&efg=eyJxZV9ncm91cHMiOlsiaWdkX2Jlc3RfZWZmb3J0X2ltYWdlOnRlc3QiXX0%3D&_nc_ohc=ENcWVENMgfIQ7kNvwGO7Mdo&_nc_oc=AdpANfzESLYFURLf2C2UC8eWmSYmg6yI9YQdOJIyBjwxk7baYRvGThWGtS3wQVOqTKk&_nc_zt=23&_nc_ht=scontent-sin11-1.cdninstagram.com&_nc_ss=7a32e&oh=03_Q7cD4wFm4rWvxJfFB7TUniqnwDN4ETjr53pmKbr3dJ9Xs5rh5Q&oe=69F0A1EB" 
        alt="profile" 
        class="avatar"
      />

      <!-- NAMA -->
      <h1 class="title">{{ name }}</h1>
      <p class="nim">NIM : {{ nim }}</p>

      <!-- SOCIAL -->
      <div class="social">
        <a href="https://www.instagram.com/aegryn/" target="_blank">📸</a>
      </div>

      <!-- ABOUT -->
      <div class="about">
        <h3>About Me</h3>
        <p>
          Saya Novri Ferdiansyah, mahasiswa UIN SUSKA RIAU yang sedang belajar pengembangan web
          menggunakan Vue.js dan teknologi modern lainnya.
        </p>
      </div>

      <!-- PORTFOLIO -->
      <div class="portfolio">
        <h3>Portofolio</h3>

        <div class="project" v-for="(p, i) in projects" :key="i">
          <h4>{{ p.title }}</h4>
          <p>{{ p.desc }}</p>
        </div>
      </div>

      <!-- BUTTON -->
    <a href="https://wa.me/6289669648414?text=Halo%20saya%20tertarik%20dengan%20website%20Anda" 
        target="_blank" class="btn"> Contact Me
    </a>

    </div>

  </div>
</template>