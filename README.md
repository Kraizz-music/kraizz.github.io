<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kraizz | Official Website</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
  <style>
    body { font-family: 'Inter', system-ui, sans-serif; }
    .hero { 
      background: linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.85)), 
                  url('https://source.unsplash.com/random/1920x1080/?music,concert') center/cover no-repeat; 
    }
  </style>
</head>
<body class="bg-black text-white">

  <!-- Hero -->
  <section class="hero min-h-screen flex items-center justify-center text-center px-6">
    <div>
      <h1 class="text-7xl md:text-8xl font-bold mb-4 tracking-tighter">KRAIZZ</h1>
      <p class="text-2xl md:text-3xl mb-10 text-gray-300">New Music • Vibes • Energy</p>
      
      <a href="https://open.spotify.com/artist/3a2vDufNXbLj8pwEHxE5sg" target="_blank" 
         class="bg-green-500 hover:bg-green-600 px-12 py-5 rounded-full text-xl font-semibold inline-flex items-center gap-4 text-black">
        <i class="fab fa-spotify text-3xl"></i> 
        LISTEN ON SPOTIFY
      </a>
    </div>
  </section>

  <!-- About -->
  <section class="py-24 px-6 max-w-4xl mx-auto text-center">
    <h2 class="text-5xl font-bold mb-10">About Kraizz</h2>
    <p class="text-lg leading-relaxed text-gray-300 max-w-2xl mx-auto">
      Rising artist bringing fresh energy to the game. Kraizz blends unique sounds with raw emotion. 
      Stay tuned for new releases and live performances.
    </p>
  </section>

  <!-- Latest / Spotify Embed -->
  <section class="py-20 bg-zinc-950 px-6">
    <div class="max-w-5xl mx-auto">
      <h2 class="text-4xl font-bold mb-10 text-center">Listen Now</h2>
      <iframe style="border-radius:12px" 
              src="https://open.spotify.com/embed/artist/3a2vDufNXbLj8pwEHxE5sg" 
              width="100%" 
              height="420" 
              allowfullscreen 
              allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
      </iframe>
    </div>
  </section>

  <!-- Contact -->
  <section class="py-24 px-6 bg-black">
    <div class="max-w-2xl mx-auto text-center">
      <h2 class="text-4xl font-bold mb-8">Business Inquiries</h2>
      <a href="mailto:ayoub@Sannib.com" 
         class="inline-flex items-center gap-3 bg-zinc-900 hover:bg-zinc-800 px-8 py-5 rounded-2xl text-xl">
        <i class="fas fa-envelope"></i>
        ayoub@Sannib.com
      </a>
      <p class="mt-6 text-gray-400">For bookings, collaborations, and press</p>
    </div>
  </section>

  <!-- Socials -->
  <section class="py-20 text-center border-t border-zinc-900">
    <h2 class="text-3xl font-bold mb-10">Connect With Kraizz</h2>
    <div class="flex justify-center gap-10 text-5xl">
      <!-- Add your actual links below -->
      <a href="#" class="hover:text-pink-500 transition-colors"><i class="fab fa-instagram"></i></a>
      <a href="#" class="hover:text-cyan-500 transition-colors"><i class="fab fa-tiktok"></i></a>
      <a href="#" class="hover:text-blue-500 transition-colors"><i class="fab fa-x-twitter"></i></a>
      <a href="#" class="hover:text-red-500 transition-colors"><i class="fab fa-youtube"></i></a>
    </div>
  </section>

  <footer class="py-10 text-center text-gray-500 text-sm">
    <p>© 2026 Kraizz • All Rights Reserved</p>
    <p class="mt-2">Business Email: ayoub@Sannib.com</p>
  </footer>
</body>
</html>
