<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg"
     width="760" height="200" viewBox="0 0 760 200" preserveAspectRatio="xMidYMid meet">
  <!-- Background rounded card -->
  <defs>
    <linearGradient id="g1" x1="0" x2="1" y1="0" y2="1">
      <stop offset="0%" stop-color="#7b2ff7">
        <animate attributeName="stop-color" dur="6s" repeatCount="indefinite"
                 values="#7b2ff7;#1fd1f9;#ff6fd8;#7b2ff7" />
      </stop>
      <stop offset="100%" stop-color="#1fd1f9">
        <animate attributeName="stop-color" dur="8s" repeatCount="indefinite"
                 values="#1fd1f9;#ff6fd8;#7b2ff7;#1fd1f9" />
      </stop>
    </linearGradient>

    <!-- soft glow filter -->
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="8" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>

    <!-- small moving dots pattern -->
    <g id="dots">
      <circle r="3" fill="white" opacity="0.08"/>
    </g>
  </defs>

  <!-- Card background -->
  <rect x="12" y="12" rx="18" ry="18" width="736" height="176"
        fill="url(#g1)" filter="url(#glow)" stroke="#ffffff22" stroke-width="1"/>

  <!-- decorative animated blobs -->
  <g transform="translate(90,100)">
    <ellipse cx="0" cy="0" rx="60" ry="34" fill="#ffffff11">
      <animate attributeName="rx" dur="6s" values="50;70;50" repeatCount="indefinite"/>
      <animate attributeName="ry" dur="7s" values="28;40;28" repeatCount="indefinite"/>
    </ellipse>
  </g>

  <g transform="translate(650,70)">
    <ellipse cx="0" cy="0" rx="36" ry="20" fill="#00000011">
      <animate attributeName="cx" dur="5s" values="0;8;0" repeatCount="indefinite"/>
      <animate attributeName="opacity" dur="4s" values="0.12;0.06;0.12" repeatCount="indefinite"/>
    </ellipse>
  </g>

  <!-- Left: avatar circle (simple) -->
  <g transform="translate(56,100)">
    <circle cx="0" cy="0" r="42" fill="#ffffff22" stroke="#ffffff33" stroke-width="1.2"/>
    <text x="0" y="8" font-family="Segoe UI, Roboto, sans-serif" font-size="28" text-anchor="middle"
          fill="white" fill-opacity="0.95" font-weight="700">A</text>
    <!-- subtle pulse -->
    <circle cx="0" cy="0" r="42" fill="none" stroke="#ffffff66" stroke-width="2" opacity="0.12">
      <animate attributeName="r" dur="2.8s" values="42;50;42" repeatCount="indefinite"/>
      <animate attributeName="opacity" dur="2.8s" values="0.12;0.02;0.12" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- Right: text lines -->
  <g transform="translate(140,70)">
    <text x="0" y="18" font-family="Inter, Roboto, sans-serif" font-size="26" fill="white" font-weight="700">
      Ali Abbas
    </text>

    <text x="0" y="46" font-family="Inter, Roboto, sans-serif" font-size="14" fill="#ffffffcc">
      Software Engineer • Java | DSA | Web
    </text>

    <!-- dynamic "status" bubble -->
    <g transform="translate(0,72)">
      <rect x="0" y="-14" rx="12" ry="12" width="220" height="28" fill="#00000022"/>
      <text x="12" y="6" font-size="12" font-family="Segoe UI, Roboto" fill="#ffffffcc">
        crafting code, learning & building
      </text>
      <!-- tiny moving dots to the right -->
      <g transform="translate(190,0)" opacity="0.9">
        <use href="#dots" transform="translate(0,-6)"/>
        <use href="#dots" transform="translate(14,-2)"/>
        <use href="#dots" transform="translate(28,6)"/>
        <animateTransform attributeName="transform" type="translate" dur="3s"
                          values="190,0;195,0;190,0" repeatCount="indefinite"/>
      </g>
    </g>
  </g>

  <!-- Center-right: rotating code brackets as an icon -->
  <g transform="translate(520,105)">
    <g id="brackets" transform="rotate(0)">
      <path d="M -36,-20 L -28,-20 L -10,0 L -28,20 L -36,20 L -16,0 Z"
            fill="#ffffff" fill-opacity="0.92" transform="scale(0.5)">
        <animate attributeName="fill-opacity" dur="3.6s" values="0.9;0.35;0.9" repeatCount="indefinite"/>
      </path>

      <path d="M 36,-20 L 28,-20 L 10,0 L 28,20 L 36,20 L 16,0 Z"
            fill="#ffffff" fill-opacity="0.92" transform="scale(0.5)">
        <animate attributeName="fill-opacity" dur="3.6s" values="0.9;0.35;0.9" repeatCount="indefinite"/>
      </path>

      <!-- center angle bracket -->
      <polyline points="-6,-14 -2,-10 6,0 -2,10 -6,14" stroke="#ffffff" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round">
        <animate attributeName="stroke-opacity" dur="2.4s" values="1;0.25;1" repeatCount="indefinite"/>
      </polyline>
    </g>

    <!-- rotation -->
    <animateTransform href="#brackets" attributeName="transform"
                      type="rotate" dur="10s" from="0 0 0" to="360 0 0" repeatCount="indefinite"/>
  </g>

  <!-- bottom-left: subtle sparkles -->
  <g transform="translate(40,170)" opacity="0.6">
    <circle cx="0" cy="0" r="2" fill="white">
      <animate attributeName="opacity" dur="2.2s" values="0.2;0.9;0.2" repeatCount="indefinite"/>
    </circle>
    <circle cx="24" cy="-4" r="1.6" fill="white">
      <animate attributeName="opacity" dur="1.8s" values="0.1;0.8;0.1" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- small accessibility hint (hidden off-canvas for plain-text fallback) -->
  <desc>Animated profile card for GitHub README — shows name, short tagline and animated icon.</desc>
</svg>
