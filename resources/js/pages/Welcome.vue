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
                            <path
                                d="M293.243 82.6472C274.139 75.57 254.869 72.031 235.434 72.0303L177.366 172.607C196.801 172.608 216.071 176.147 235.175 183.224L293.243 82.6472Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M394.118 194.257C395.112 182.973 391.301 169.872 382.688 154.953L324.619 255.53C333.233 270.448 337.044 283.55 336.05 294.834L394.118 194.257Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M235.432 72.0311C216.88 72.0304 202.027 75.5681 190.875 82.6442L132.806 183.221C143.959 176.145 158.812 172.607 177.363 172.608L235.432 72.0311Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M265.59 124.25C276.191 124.251 286.24 127.12 295.737 132.858L237.669 233.435C228.172 227.697 218.123 224.828 207.522 224.827L265.59 124.25Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M295.719 132.859C305.326 138.406 312.78 145.77 318.081 154.95L260.013 255.527C254.712 246.347 247.258 238.983 237.651 233.436L295.719 132.859Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M387.218 217.608C391.227 210.66 393.527 202.874 394.117 194.25L336.049 294.827C335.459 303.451 333.159 311.237 329.15 318.185L387.218 217.608Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M245.211 132.577C248.413 127.03 255.204 124.257 265.584 124.258L207.516 224.835C197.136 224.834 190.345 227.607 187.143 233.154L245.211 132.577Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M318.094 154.945C322.842 163.17 324.002 171.107 321.573 178.757L263.505 279.334C265.934 271.684 264.774 263.746 260.026 255.522L318.094 154.945Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M176.925 96.6737C180.127 91.1249 184.776 86.4503 190.871 82.6499L132.803 183.227C126.708 187.027 122.059 191.702 118.857 197.25L176.925 96.6737Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M387.226 217.606C385.989 219.749 384.59 221.813 383.028 223.797L324.96 324.373C326.522 322.39 327.921 320.326 329.157 318.183L387.226 217.606Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M317.269 188.408C319.087 185.262 320.519 182.045 321.562 178.758L263.494 279.335C262.451 282.622 261.019 285.839 259.201 288.985L317.269 188.408Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M245.208 132.573C241.895 137.928 243 145.387 248.522 154.95L190.454 255.527C184.932 245.964 183.827 238.505 187.14 233.15L245.208 132.573Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M176.93 96.6719C174.331 101.175 172.686 106.255 171.993 111.91L113.925 212.487C114.618 206.831 116.263 201.752 118.862 197.249L176.93 96.6719Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M317.266 188.413C314.853 192.589 311.757 196.64 307.978 200.566L249.91 301.143C253.689 297.216 256.785 293.166 259.198 288.99L317.266 188.413Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M464.198 304.708L435.375 254.789L377.307 355.366L406.13 405.285L464.198 304.708Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M353.209 254.787C366.68 242.548 376.618 232.22 383.023 223.805L324.955 324.382C318.55 332.797 308.612 343.124 295.141 355.364L353.209 254.787Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M435.37 254.787L353.212 254.784L295.144 355.361L377.302 355.364L435.37 254.787Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M183.921 154.947L248.521 154.95L190.453 255.527L125.853 255.524L183.921 154.947Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M171.992 111.914C170.668 124.537 174.643 138.881 183.92 154.947L125.852 255.524C116.575 239.458 112.599 225.114 113.924 212.491L171.992 111.914Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M307.987 200.562C301.251 207.256 291.203 216.244 277.842 227.528L219.774 328.105C233.135 316.821 243.183 307.832 249.919 301.139L307.987 200.562Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M15.5469 75.1797L44.5359 125.386L-13.5321 225.963L-42.5212 175.756L15.5469 75.1797Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M277.836 227.536C264.033 238.82 253.708 247.904 246.862 254.789L188.794 355.366C195.64 348.481 205.965 339.397 219.768 328.113L277.836 227.536Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M275.358 304.706L464.189 304.713L406.12 405.29L217.29 405.283L275.358 304.706Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M44.5279 125.39L67.3864 125.39L9.31834 225.967L-13.5401 225.966L44.5279 125.39Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M101.341 75.1911L233.863 304.705L175.795 405.282L43.2733 175.768L101.341 75.1911ZM15.5431 75.19L-42.525 175.767L43.277 175.77L101.345 75.1932L15.5431 75.19Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M246.866 254.784L246.534 254.784L188.466 355.361L188.798 355.361L246.866 254.784Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M246.539 254.781L275.362 304.701L217.294 405.277L188.471 355.358L246.539 254.781Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M67.3906 125.391L170.923 304.698L112.855 405.275L9.32257 225.967L67.3906 125.391Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                            <path
                                d="M170.921 304.699L233.865 304.701L175.797 405.278L112.853 405.276L170.921 304.699Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="bevel"
                            />
                        </g>
                        <g
                            class="translate-y-0 opacity-100 transition-all delay-300 duration-750 starting:translate-y-4 starting:opacity-0"
                            :style="{ mixBlendMode: 'hard-light' }"
                        >
                            <path
                                d="M246.544 254.79L246.875 254.79C253.722 247.905 264.046 238.82 277.849 227.537C291.21 216.253 301.259 207.264 307.995 200.57C314.62 193.685 319.147 186.418 321.577 178.768C324.006 171.117 322.846 163.18 318.097 154.956C312.796 145.775 305.342 138.412 295.735 132.865C286.238 127.127 276.189 124.258 265.588 124.257C255.208 124.257 248.416 127.03 245.214 132.576C241.902 137.931 243.006 145.39 248.528 154.953L183.928 154.951C174.652 138.885 170.676 124.541 172 111.918C173.546 99.2946 179.84 89.5408 190.882 82.6559C202.035 75.5798 216.887 72.0421 235.439 72.0428C254.874 72.0435 274.144 75.5825 293.248 82.6598C312.242 89.5457 329.579 99.3005 345.261 111.924C360.942 124.548 373.421 138.892 382.697 154.958C391.311 169.877 395.121 182.978 394.128 194.262C393.355 205.546 389.656 215.396 383.031 223.811C376.627 232.226 366.688 242.554 353.217 254.794L435.375 254.797L464.198 304.716L275.367 304.709L246.544 254.79Z"
                                fill="#4B0600"
                            />
                            <path
                                d="M246.544 254.79L246.875 254.79C253.722 247.905 264.046 238.82 277.849 227.537C291.21 216.253 301.259 207.264 307.995 200.57C314.62 193.685 319.147 186.418 321.577 178.768C324.006 171.117 322.846 163.18 318.097 154.956C312.796 145.775 305.342 138.412 295.735 132.865C286.238 127.127 276.189 124.258 265.588 124.257C255.208 124.257 248.416 127.03 245.214 132.576C241.902 137.931 243.006 145.39 248.528 154.953L183.928 154.951C174.652 138.885 170.676 124.541 172 111.918C173.546 99.2946 179.84 89.5408 190.882 82.6559C202.035 75.5798 216.887 72.0421 235.439 72.0428C254.874 72.0435 274.144 75.5825 293.248 82.6598C312.242 89.5457 329.579 99.3005 345.261 111.924C360.942 124.548 373.421 138.892 382.697 154.958C391.311 169.877 395.121 182.978 394.128 194.262C393.355 205.546 389.656 215.396 383.031 223.811C376.627 232.226 366.688 242.554 353.217 254.794L435.375 254.797L464.198 304.716L275.367 304.709L246.544 254.79Z"
                                stroke="#FF750F"
                                stroke-width="1"
                                stroke-linejoin="round"
                            />
                        </g>
                        <g
                            class="translate-y-0 opacity-100 transition-all delay-300 duration-750 starting:translate-y-4 starting:opacity-0"
                            :style="{ mixBlendMode: 'hard-light' }"
                        >
                            <path
                                d="M67.41 125.402L44.5515 125.401L15.5625 75.1953L101.364 75.1985L233.886 304.712L170.942 304.71L67.41 125.402Z"
                                fill="#4B0600"
                            />
                            <path
                                d="M67.41 125.402L44.5515 125.401L15.5625 75.1953L101.364 75.1985L233.886 304.712L170.942 304.71L67.41 125.402Z"
                                stroke="#FF750F"
                                stroke-width="1"
                            />
                        </g>
                    </svg>
                    <div
                        class="absolute inset-0 rounded-t-lg shadow-[inset_0px_0px_0px_1px_rgba(26,26,0,0.16)] lg:overflow-hidden lg:rounded-t-none lg:rounded-r-lg dark:shadow-[inset_0px_0px_0px_1px_#fffaed2d]"
                    />
                </div>
            </main>
        </div>
        <div class="hidden h-14.5 lg:block"></div>
    </div>
</template>
