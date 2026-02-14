<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luissa 💖</title>
<style>
body{margin:0;overflow:hidden;background:black;}
#nombre{
position:absolute;
top:50%;left:50%;
transform:translate(-50%,-50%);
font-size:70px;
color:#ff4da6;
text-shadow:0 0 30px #ff4da6,0 0 60px #ff99cc;
pointer-events:none;
}
</style>
</head>

<body>
<div id="nombre">Luissa</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(70,innerWidth/innerHeight,0.1,2000);
camera.position.z = 500;

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
document.body.appendChild(renderer.domElement);

/* ⭐ ESTRELLAS */
const starGeo = new THREE.BufferGeometry();
const starCount = 1500;
const starPos = [];
for(let i=0;i<starCount;i++){
starPos.push((Math.random()-0.5)*2000);
starPos.push((Math.random()-0.5)*2000);
starPos.push((Math.random()-0.5)*2000);
}
starGeo.setAttribute('position', new THREE.Float32BufferAttribute(starPos,3));
const stars = new THREE.Points(starGeo,new THREE.PointsMaterial({size:2}));
scene.add(stars);

/* 🪐 PLANETA */
const planetGeo = new THREE.SphereGeometry(120,64,64);
const planetMat = new THREE.MeshStandardMaterial({
color:0xff4da6,
emissive:0x330011,
metalness:0.4,
roughness:0.6
});
const planet = new THREE.Mesh(planetGeo,planetMat);
scene.add(planet);

/* 💡 LUZ */
const light = new THREE.PointLight(0xff99cc,2,1000);
light.position.set(200,200,300);
scene.add(light);

/* 💍 ANILLO REAL */
const ringGeo = new THREE.RingGeometry(180,260,128);
const ringMat = new THREE.MeshBasicMaterial({
color:0xff66aa,
side:THREE.DoubleSide,
transparent:true,
opacity:0.85
});
const ring = new THREE.Mesh(ringGeo,ringMat);
ring.rotation.x = Math.PI/2.4;
scene.add(ring);

/* 🌻 GIRASOLES EN EL ANILLO */
const textureLoader = new THREE.TextureLoader();
const sunflowerTex = textureLoader.load("https://i.imgur.com/9XqQZ6P.png");

const flowers = new THREE.Group();
scene.add(flowers);

for(let i=0;i<20;i++){
const spriteMat = new THREE.SpriteMaterial({map:sunflowerTex});
const sprite = new THREE.Sprite(spriteMat);

const angle = (i/20)*Math.PI*2;
sprite.position.set(
Math.cos(angle)*220,
Math.sin(angle)*50,
Math.sin(angle)*120
);

sprite.scale.set(40,40,1);
flowers.add(sprite);
}

/* 💖 TEXTOS PEGADOS AL ANILLO */
function crearTexto(txt,color,angulo){
const canvas = document.createElement("canvas");
canvas.width=512;canvas.height=256;
const ctx = canvas.getContext("2d");

ctx.fillStyle="rgba(0,0,0,0)";
ctx.fillRect(0,0,512,256);

ctx.fillStyle=color;
ctx.font="bold 70px Arial";
ctx.textAlign="center";
ctx.fillText(txt,256,150);

const texture = new THREE.CanvasTexture(canvas);
const material = new THREE.SpriteMaterial({map:texture});
const sprite = new THREE.Sprite(material);

sprite.position.set(
Math.cos(angulo)*220,
Math.sin(angulo)*50,
Math.sin(angulo)*120
);

sprite.scale.set(120,60,1);
scene.add(sprite);
}

const palabras=[
"Te amo","Mi amor","Para siempre","Mi vida",
"Amor eterno","Eres todo","Mi corazón"
];

const colores=[
"#ff4da6","#ffd700","#00ffff","#ffffff","#ff99cc"
];

for(let i=0;i<palabras.length;i++){
crearTexto(
palabras[i],
colores[i%colores.length],
(i/palabras.length)*Math.PI*2
);
}

/* 🎮 MOVIMIENTO TÁCTIL */
let mx=0,my=0;

addEventListener("mousemove",e=>{
mx=(e.clientX/innerWidth-0.5)*2;
my=(e.clientY/innerHeight-0.5)*2;
});

addEventListener("touchmove",e=>{
mx=(e.touches[0].clientX/innerWidth-0.5)*2;
my=(e.touches[0].clientY/innerHeight-0.5)*2;
});

/* 🔄 ANIMACIÓN */
function animate(){
requestAnimationFrame(animate);

ring.rotation.z += 0.003;
flowers.rotation.z += 0.003;

scene.rotation.y = mx*0.4;
scene.rotation.x = my*0.2;

stars.rotation.y += 0.0005;

renderer.render(scene,camera);
}
animate();

addEventListener("resize",()=>{
camera.aspect=innerWidth/innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
