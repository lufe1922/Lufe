<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luissa 💖</title>
<style>
  * { margin: 0; padding: 0; }
  body {
    overflow: hidden;
    background: #000;
    font-family: Arial, sans-serif;
  }
  
  #nombre {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: clamp(30px, 10vw, 70px);
    color: #ff4da6;
    text-shadow: 0 0 30px #ff4da6, 0 0 60px #ff99cc;
    pointer-events: none;
    z-index: 10;
  }
  
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
</style>
</head>
<body>
<div id="nombre">Luissa</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
  try {
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(70, window.innerWidth/window.innerHeight, 0.1, 2000);
    camera.position.z = 500;

    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setClearColor(0x000000);
    document.body.appendChild(renderer.domElement);

    // ⭐ ESTRELLAS
    const starGeo = new THREE.BufferGeometry();
    const starCount = 1500;
    const starPos = new Float32Array(starCount * 3);
    for(let i = 0; i < starCount * 3; i++) {
      starPos[i] = (Math.random() - 0.5) * 2000;
    }
    starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
    const stars = new THREE.Points(
      starGeo,
      new THREE.PointsMaterial({ size: 2, color: 0xffffff })
    );
    scene.add(stars);

    // 🪐 PLANETA
    const planetGeo = new THREE.SphereGeometry(120, 64, 64);
    const planetMat = new THREE.MeshStandardMaterial({
      color: 0xff4da6,
      emissive: 0x330011,
      metalness: 0.4,
      roughness: 0.6
    });
    const planet = new THREE.Mesh(planetGeo, planetMat);
    scene.add(planet);

    // 💡 LUZ
    const light = new THREE.PointLight(0xff99cc, 2, 1000);
    light.position.set(200, 200, 300);
    scene.add(light);

    // 💍 ANILLO
    const ringGeo = new THREE.RingGeometry(180, 260, 128);
    const ringMat = new THREE.MeshBasicMaterial({
      color: 0xff66aa,
      side: THREE.DoubleSide,
      transparent: true,
      opacity: 0.85
    });
    const ring = new THREE.Mesh(ringGeo, ringMat);
    ring.rotation.x = Math.PI / 2.4;
    scene.add(ring);

    // 💖 TEXTOS EN EL ANILLO
    function crearTexto(txt, color, angulo) {
      const canvas = document.createElement("canvas");
      canvas.width = 512;
      canvas.height = 256;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "rgba(0,0,0,0)";
      ctx.fillRect(0, 0, 512, 256);

      ctx.fillStyle = color;
      ctx.font = "bold 70px Arial";
      ctx.textAlign = "center";
      ctx.fillText(txt, 256, 150);

      const texture = new THREE.CanvasTexture(canvas);
      const material = new THREE.SpriteMaterial({ map: texture });
      const sprite = new THREE.Sprite(material);

      sprite.position.set(
        Math.cos(angulo) * 220,
        Math.sin(angulo) * 50,
        Math.sin(angulo) * 120
      );

      sprite.scale.set(120, 60, 1);
      scene.add(sprite);
    }

    const palabras = ["Te amo", "Mi amor", "Para siempre", "Mi vida", "Amor eterno", "Eres todo", "Mi corazón"];
    const colores = ["#ff4da6", "#ffd700", "#00ffff", "#ffffff", "#ff99cc"];

    for(let i = 0; i < palabras.length; i++) {
      crearTexto(
        palabras[i],
        colores[i % colores.length],
        (i / palabras.length) * Math.PI * 2
      );
    }

    // 🎮 MOVIMIENTO
    let mx = 0, my = 0;

    document.addEventListener("mousemove", (e) => {
      mx = (e.clientX / window.innerWidth - 0.5) * 2;
      my = (e.clientY / window.innerHeight - 0.5) * 2;
    });

    document.addEventListener("touchmove", (e) => {
      mx = (e.touches[0].clientX / window.innerWidth - 0.5) * 2;
      my = (e.touches[0].clientY / window.innerHeight - 0.5) * 2;
    });

    // 🔄 ANIMACIÓN
    function animate() {
      requestAnimationFrame(animate);

      ring.rotation.z += 0.003;
      scene.rotation.y = mx * 0.4;
      scene.rotation.x = my * 0.2;
      stars.rotation.y += 0.0005;

      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

  } catch(e) {
    console.error("Error:", e);
    document.body.innerHTML = "<h1 style='color: #ff4da6; text-align: center; margin-top: 50px;'>Error al cargar Three.js</h1>";
  }
</script>
</body>
</html>
