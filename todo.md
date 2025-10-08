something like this ?

function setupLights() {
// Ambient light
const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
scene.add(ambientLight);

// Main directional light
const mainLight = new THREE.DirectionalLight(0xffffff, 0.8);
mainLight.position.set(50, 80, 50);
mainLight.castShadow = true;
mainLight.shadow.mapSize.width = 2048;
mainLight.shadow.mapSize.height = 2048;
mainLight.shadow.camera.left = -100;
mainLight.shadow.camera.right = 100;
mainLight.shadow.camera.top = 100;
mainLight.shadow.camera.bottom = -100;
scene.add(mainLight);

// Fill light
const fillLight = new THREE.DirectionalLight(0xffffff, 0.3);
fillLight.position.set(-50, 40, -50);
scene.add(fillLight);

// Back light for depth
const backLight = new THREE.DirectionalLight(0xffffff, 0.2);
backLight.position.set(0, 50, -80);
scene.add(backLight);
}

baseBox = new THREE.Mesh(geometry, material);
baseBox.position.y = BASE_HEIGHT / 2;
baseBox.castShadow = true;
baseBox.receiveShadow = true;
scene.add(baseBox);

// Ground plane for shadows
const groundGeometry = new THREE.PlaneGeometry(200, 200);
const groundMaterial = new THREE.ShadowMaterial({ opacity: 0.3 });
const ground = new THREE.Mesh(groundGeometry, groundMaterial);
ground.rotation.x = -Math.PI / 2;
ground.position.y = -0.1;
ground.receiveShadow = true;
scene.add(ground);
}
