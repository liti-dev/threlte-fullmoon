<script>
	import { T } from '@threlte/core';
	import { useGltf, OrbitControls, useGltfAnimations } from '@threlte/extras';
	import { onMount } from 'svelte';

	const kitchen = useGltf('models/kitchen.glb');
	const robot = useGltf('models/cute_robot.glb');
	const moon = useGltf('models/moon.glb');
	const lantern = useGltf('models/lantern.glb');
	const { actions } = useGltfAnimations(robot);

	let robotPosition = $state({ x: 0, y: -1.5, z: 2 });
	let robotRotation = $state({ x: 0, y: 0, z: 0 });

	const moveSpeed = 0.2;
	const rotateSpeed = 0.1;

	$effect(() => {
		$actions['Take 001']?.play();
	});

	onMount(() => {
		const handleKeyDown = (event) => {
			switch (event.key) {
				case 'ArrowUp':
					robotPosition.z -= moveSpeed;
					break;
				case 'ArrowDown':
					robotPosition.z += moveSpeed;
					break;
				case 'ArrowLeft':
					robotRotation.y += rotateSpeed;
					break;
				case 'ArrowRight':
					robotRotation.y -= rotateSpeed;
					break;
			}
		};

		window.addEventListener('keydown', handleKeyDown);

		return () => {
			window.removeEventListener('keydown', handleKeyDown);
		};
	});
</script>

<!-- Starfield bg -->
<T.Mesh position={[0, 0, -50]}>
	<T.SphereGeometry args={[100, 32, 32]} />
	<T.MeshBasicMaterial color="#000011" side={1} />
</T.Mesh>

<!-- Stars -->
{#each Array(200) as _, i}
	<T.Mesh
		position={[
			(Math.random() - 0.5) * 200,
			(Math.random() - 0.5) * 200,
			(Math.random() - 0.5) * 200
		]}
	>
		<T.SphereGeometry args={[0.1, 8, 8]} />
		<T.MeshBasicMaterial color="#ffffff" />
	</T.Mesh>
{/each}

<T.PerspectiveCamera makeDefault position={[7, 4, 8]} fov={45} near={0.1} far={300}>
	<OrbitControls enableDamping target={[0, 0, 0]} />
</T.PerspectiveCamera>

<!-- sky -->
<T.AmbientLight intensity={0.02} color="#000022" />

<!-- kitchen spotlight -->
<T.SpotLight
	position={[0, 10, -2]}
	intensity={20}
	color="#ffffff"
	angle={1.2}
	penumbra={0.2}
	distance={20}
	castShadow
>
	<T.Object3D position={[0, -1.5, -2]} />
</T.SpotLight>

<!-- more kitchen fill light -->
<T.PointLight position={[-2, 4, -2]} intensity={20} color="#ffeeaa" distance={8} decay={2} />
<T.PointLight position={[2, 4, -2]} intensity={20} color="#ffeeaa" distance={8} decay={2} />

<!-- robot spotlight -->
<T.SpotLight
	position={[robotPosition.x, 8, robotPosition.z + 4]}
	intensity={50}
	color="#ffffff"
	angle={0.8}
	penumbra={0.2}
	distance={15}
	castShadow
>
	<T.Object3D position={[robotPosition.x, robotPosition.y, robotPosition.z]} />
</T.SpotLight>

<!-- Robot fill lights (follow robot) -->
<T.PointLight
	position={[robotPosition.x - 1.5, 3, robotPosition.z + 1]}
	intensity={3}
	color="#aaccff"
	distance={6}
	decay={2}
/>
<T.PointLight
	position={[robotPosition.x + 1.5, 3, robotPosition.z + 1]}
	intensity={3}
	color="#ffccaa"
	distance={6}
	decay={2}
/>

<!-- Main lantern light -->
<T.PointLight
	position={[-3, 1, 1]}
	intensity={8}
	color="#ffaa44"
	distance={12}
	decay={2}
	castShadow
/>

<!-- lantern spotlight -->
<T.SpotLight
	position={[-3, 1.2, 1]}
	intensity={6}
	color="#ff9933"
	angle={1.5}
	penumbra={0.5}
	distance={15}
	castShadow
>
	<T.Object3D position={[0, -1, 0]} />
</T.SpotLight>

<!-- lantern glow -->
<T.PointLight position={[-3, 1, 1]} intensity={3} color="#ffcc66" distance={8} decay={1} />

{#await kitchen then kitchenData}
	{console.log('Kitchen:', kitchenData)}
	<T is={kitchenData.scene} position={[0, -1.5, -2]} scale={0.12} />
{/await}

{#await robot then robotData}
	{console.log('Robot:', robotData)}
	<T
		is={robotData.scene}
		position={[robotPosition.x, robotPosition.y, robotPosition.z]}
		rotation={[robotRotation.x, robotRotation.y, robotRotation.z]}
		scale={0.6}
	/>
{/await}

{#await moon then moonData}
	<T is={moonData.scene} position={[5, 3, -1]} scale={0.2} />
{/await}

{#await lantern then lanternData}
	<T is={lanternData.scene} position={[-3, 1, 1]} scale={0.3} />
{/await}
