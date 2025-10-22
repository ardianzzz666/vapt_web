<script setup lang="ts">
import { dashboard, login, register } from '@/routes';
import { Head, Link } from '@inertiajs/vue3';

withDefaults(
  defineProps<{
    canRegister: boolean;
  }>(),
  {
    canRegister: true,
  }
);
</script>

<template>
  <Head title="Welcome">
    <link rel="preconnect" href="https://rsms.me/" />
    <link rel="stylesheet" href="https://rsms.me/inter/inter.css" />
  </Head>

  <div class="home-root">
    <div class="container">
      <div class="left">
        <h2 class="title">I'm here for NewDev</h2>
        <div class="illustration">👔</div>
        <Link v-if="$page.props.auth.user" :href="dashboard()" class="btn">OPEN NEWDEV DASHBOARD</Link>
        <a v-else href="/" class="btn">OPEN NEWDEV DASHBOARD</a>
      </div>

      <div class="center-box">Offsec Web Application</div>

      <div class="right">
        <h2 class="title">I'm here for Offsec</h2>
        <div class="illustration">💼</div>
        <Link v-if="$page.props.auth.user" :href="dashboard()" class="btn">OPEN OFFSEC DASHBOARD</Link>
        <a v-else href="/" class="btn">OPEN OFFSEC DASHBOARD</a>
      </div>

      <!-- Cleanly embedded SVG illustration (single well-formed SVG block) -->
      <div class="illustration-svg" aria-hidden="true">
        <svg
          class="hero-svg"
          viewBox="0 0 440 376"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <!-- simplified/cleaned excerpt of original artwork -->
          <g class="group-1" :style="{ mixBlendMode: 'hard-light' }">
            <path d="M188.263 355.73L188.595 355.73C195.441 348.845 205.766 339.761 219.569 328.477C232.93 317.193 242.978 308.205 249.714 301.511C256.34 294.626 260.867 287.358 263.296 279.708C265.725 272.058 264.565 264.121 259.816 255.896C254.516 246.716 247.062 239.352 237.454 233.805C227.957 228.067 217.908 225.198 207.307 225.198C196.927 225.197 190.136 227.97 186.934 233.516C183.621 238.872 184.726 246.331 190.247 255.894L125.647 255.891C116.371 239.825 112.395 225.481 113.72 212.858C115.265 200.235 121.559 190.481 132.602 183.596C143.754 176.52 158.607 172.982 177.159 172.983C196.594 172.984 215.863 176.523 234.968 183.6C253.961 190.486 271.299 200.241 286.98 212.864C302.661 225.488 315.14 239.833 324.416 255.899C333.03 270.817 336.841 283.918 335.847 295.203C335.075 306.487 331.376 316.336 324.75 324.751C318.346 333.167 308.408 343.494 294.936 355.734L377.094 355.737L405.917 405.656L217.087 405.649L188.263 355.73Z" fill="#391800"/>
            <path d="M9.11884 226.339L-13.7396 226.338L-42.7286 176.132L43.0733 176.135L175.595 405.649L112.651 405.647L9.11884 226.339Z" fill="#391800"/>
          </g>

          <g class="group-2" :style="{ mixBlendMode: 'hard-light' }">
            <path d="M246.544 254.79L246.875 254.79C253.722 247.905 264.046 238.82 277.849 227.537C291.21 216.253 301.259 207.264 307.995 200.57C314.62 193.685 319.147 186.418 321.577 178.768C324.006 171.117 322.846 163.18 318.097 154.956C312.796 145.775 305.342 138.412 295.735 132.865C286.238 127.127 276.189 124.258 265.588 124.257C255.208 124.257 248.416 127.03 245.214 132.576C241.902 137.931 243.006 145.39 248.528 154.953L183.928 154.951C174.652 138.885 170.676 124.541 172 111.918C173.546 99.2946 179.84 89.5408 190.882 82.6559C202.035 75.5798 216.887 72.0421 235.439 72.0428C254.874 72.0435 274.144 75.5825 293.248 82.6598C312.242 89.5457 329.579 99.3005 345.261 111.924C360.942 124.548 373.421 138.892 382.697 154.958C391.311 169.877 395.121 182.978 394.128 194.262C393.355 205.546 389.656 215.396 383.031 223.811C376.627 232.226 366.688 242.554 353.217 254.794L435.375 254.797L464.198 304.716L275.367 304.709L246.544 254.79Z" fill="#4B0600"/>
          </g>
        </svg>
      </div>
    </div>
  </div>
</template>

<style scoped>
:root{--left:#d46511;--right:#a3071e}
.home-root{min-height:100vh;display:flex;align-items:center;justify-content:center;background:#f5f7fa;padding:24px}
.container{width:900px;height:500px;display:flex;border-radius:15px;overflow:hidden;box-shadow:0 10px 30px rgba(0,0,0,0.1);position:relative}
.left,.right{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;position:relative;text-align:center;padding:24px}
.left{background:var(--left)}
.right{background:var(--right)}
.title{font-size:1.5rem;font-weight:600;margin-bottom:20px}
.illustration{width:120px;height:120px;margin-bottom:20px;background:rgba(255,255,255,0.2);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:2.5rem}
.btn{background:#fff;color:var(--right);border:none;padding:12px 24px;border-radius:25px;font-weight:600;cursor:pointer;text-decoration:none;margin-top:10px;transition:0.3s}
.btn:hover{opacity:0.85}
.center-box{position:absolute;background:#fff;color:var(--right);padding:15px 30px;border-radius:12px;font-weight:700;box-shadow:0 4px 10px rgba(0,0,0,0.15);z-index:10;top:50%;left:50%;transform:translate(-50%,-50%)}
.illustration-svg{position:absolute;right:0;top:50%;transform:translateY(-50%);pointer-events:none}
.hero-svg{width:420px;height:auto}
@media(max-width:768px){.container{flex-direction:column;height:auto;width:95%}.center-box{display:none}.illustration-svg{display:none}}
</style>