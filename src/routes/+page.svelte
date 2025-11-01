<script>
	// 1. Variables y constantes
	let nombre = 'Juan Pérez';
	const APP_TITLE = 'Gestión de Tareas con Svelte';

	// 2. Data Binding - campo de texto que actualiza el nombre
	let nombreUsuario = 'Usuario';

	// 3. Evento click - agregar tareas
	let nuevaTarea = '';
	let tareas = [];

	function agregarTarea() {
		if (nuevaTarea.trim() !== '') {
			tareas = [...tareas, { id: Date.now(), title: nuevaTarea, completed: false }];
			nuevaTarea = '';
		}
	}

	function eliminarTarea(id) {
		tareas = tareas.filter((t) => t.id !== id);
	}

	function toggleTarea(id) {
		tareas = tareas.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t));
	}

	// 5. Variable reactiva - número total de tareas
	$: totalTareas = tareas.length;
	$: tareasCompletadas = tareas.filter((t) => t.completed).length;
	$: tareasPendientes = totalTareas - tareasCompletadas;

	// 6. Bloque await - datos reales desde API
	let promesaTareas = fetch('https://jsonplaceholder.typicode.com/todos?_limit=5')
		.then((response) => response.json())
		.then((data) => {
			return data;
		});

	// 🆕 API de Nombres Reales - Random User API
	let promesaUsuarios = fetch('https://randomuser.me/api/?results=5&nat=es')
		.then((response) => response.json())
		.then((data) => {
			return data.results.map((user) => ({
				id: user.login.uuid,
				nombre: `${user.name.first} ${user.name.last}`,
				email: user.email,
				foto: user.picture.medium,
				ciudad: `${user.location.city}, ${user.location.country}`,
				telefono: user.phone
			}));
		});
</script>

<main>
	<h1>{APP_TITLE}</h1>

	<!-- 1. Mostrar variable y constante -->
	<div class="info-box">
		<h2>1. Variables y Constantes</h2>
		<p><strong>Variable nombre:</strong> {nombre}</p>
		<p><strong>Constante APP_TITLE:</strong> {APP_TITLE}</p>
	</div>

	<!-- 2. Data Binding -->
	<div class="section">
		<h2>2. Data Binding</h2>
		<label>
			Ingresa tu nombre:
			<input type="text" bind:value={nombreUsuario} placeholder="Escribe tu nombre" />
		</label>
		<p class="greeting">¡Hola, {nombreUsuario}! 👋</p>
	</div>

	<!-- 3. Evento click y agregar tareas -->
	<div class="section">
		<h2>3. Agregar Tareas (Evento Click)</h2>
		<div class="add-task">
			<input
				type="text"
				bind:value={nuevaTarea}
				placeholder="Nueva tarea..."
				on:keypress={(e) => e.key === 'Enter' && agregarTarea()}
			/>
			<button on:click={agregarTarea}>Agregar Tarea</button>
		</div>
	</div>

	<!-- 5. Variable reactiva - contador -->
	<div class="stats">
		<h2>5. Variables Reactivas</h2>
		<div class="stats-grid">
			<div class="stat-card">
				<span class="stat-number">{totalTareas}</span>
				<span class="stat-label">Total</span>
			</div>
			<div class="stat-card">
				<span class="stat-number">{tareasPendientes}</span>
				<span class="stat-label">Pendientes</span>
			</div>
			<div class="stat-card">
				<span class="stat-number">{tareasCompletadas}</span>
				<span class="stat-label">Completadas</span>
			</div>
		</div>
	</div>

	<!-- 4. Bloques if y each - mostrar lista de tareas -->
	<div class="section">
		<h2>4. Bloques If y Each - Mis Tareas</h2>
		{#if tareas.length > 0}
			<ul class="task-list">
				{#each tareas as tarea (tarea.id)}
					<li class="task-item" class:completed={tarea.completed}>
						<input
							type="checkbox"
							checked={tarea.completed}
							on:change={() => toggleTarea(tarea.id)}
						/>
						<span class="task-title">{tarea.title}</span>
						<button class="btn-delete" on:click={() => eliminarTarea(tarea.id)}>🗑️</button>
					</li>
				{/each}
			</ul>
		{:else}
			<p class="empty-message">No hay tareas. ¡Agrega una nueva tarea arriba!</p>
		{/if}
	</div>

	<!-- 6. Bloque await - datos desde API -->
	<div class="section">
		<h2>6. Bloque Await - Tareas desde API</h2>
		{#await promesaTareas}
			<p class="loading">⏳ Cargando tareas desde la API...</p>
		{:then tareasAPI}
			<ul class="api-task-list">
				{#each tareasAPI as tarea}
					<li class="api-task-item" class:completed={tarea.completed}>
						<span class="task-id">#{tarea.id}</span>
						<span class="task-title">{tarea.title}</span>
						<span class="status">{tarea.completed ? '✅' : '⏸️'}</span>
					</li>
				{/each}
			</ul>
		{:catch error}
			<p class="error">❌ Error al cargar tareas: {error.message}</p>
		{/await}
	</div>

	<!-- 🆕 USUARIOS REALES DESDE API -->
	<div class="section">
		<h2>🆕 Bloque Await - Usuarios Reales (Random User API)</h2>
		{#await promesaUsuarios}
			<p class="loading">⏳ Cargando usuarios desde la API...</p>
		{:then usuarios}
			<div class="users-grid">
				{#each usuarios as usuario}
					<div class="user-card">
						<img src={usuario.foto} alt={usuario.nombre} class="user-photo" />
						<div class="user-info">
							<h3 class="user-name">{usuario.nombre}</h3>
							<p class="user-detail">📧 {usuario.email}</p>
							<p class="user-detail">📍 {usuario.ciudad}</p>
							<p class="user-detail">📱 {usuario.telefono}</p>
						</div>
					</div>
				{/each}
			</div>
		{:catch error}
			<p class="error">❌ Error al cargar usuarios: {error.message}</p>
		{/await}
	</div>
</main>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell,
			sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
	}

	main {
		max-width: 900px;
		margin: 0 auto;
		padding: 2rem;
	}

	h1 {
		color: white;
		text-align: center;
		font-size: 2.5rem;
		margin-bottom: 2rem;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
	}

	h2 {
		color: #333;
		font-size: 1.3rem;
		margin-bottom: 1rem;
		border-bottom: 2px solid #667eea;
		padding-bottom: 0.5rem;
	}

	.info-box,
	.section {
		background: white;
		padding: 1.5rem;
		border-radius: 12px;
		margin-bottom: 1.5rem;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.info-box p {
		margin: 0.5rem 0;
		font-size: 1.1rem;
	}

	label {
		display: block;
		margin-bottom: 0.5rem;
		font-weight: 600;
		color: #555;
	}

	input[type='text'] {
		width: 100%;
		padding: 0.75rem;
		border: 2px solid #e0e0e0;
		border-radius: 8px;
		font-size: 1rem;
		transition: border-color 0.3s;
		box-sizing: border-box;
	}

	input[type='text']:focus {
		outline: none;
		border-color: #667eea;
	}

	.greeting {
		margin-top: 1rem;
		font-size: 1.3rem;
		color: #667eea;
		font-weight: bold;
	}

	.add-task {
		display: flex;
		gap: 0.5rem;
	}

	.add-task input {
		flex: 1;
	}

	button {
		padding: 0.75rem 1.5rem;
		background: #667eea;
		color: white;
		border: none;
		border-radius: 8px;
		font-size: 1rem;
		font-weight: 600;
		cursor: pointer;
		transition: background 0.3s;
	}

	button:hover {
		background: #5568d3;
	}

	button:active {
		transform: scale(0.98);
	}

	.stats {
		background: white;
		padding: 1.5rem;
		border-radius: 12px;
		margin-bottom: 1.5rem;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
		gap: 1rem;
		margin-top: 1rem;
	}

	.stat-card {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		padding: 1.5rem;
		border-radius: 10px;
		text-align: center;
		color: white;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
	}

	.stat-number {
		display: block;
		font-size: 2.5rem;
		font-weight: bold;
		margin-bottom: 0.5rem;
	}

	.stat-label {
		display: block;
		font-size: 0.9rem;
		opacity: 0.9;
	}

	.task-list,
	.api-task-list {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.task-item,
	.api-task-item {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1rem;
		background: #f8f9fa;
		border: 2px solid #e0e0e0;
		border-radius: 8px;
		margin-bottom: 0.5rem;
		transition: all 0.3s;
	}

	.task-item:hover,
	.api-task-item:hover {
		border-color: #667eea;
		transform: translateX(5px);
	}

	.task-item.completed {
		opacity: 0.6;
		background: #e8f5e9;
	}

	.task-item.completed .task-title {
		text-decoration: line-through;
	}

	.task-title {
		flex: 1;
		font-size: 1rem;
	}

	.task-id {
		background: #667eea;
		color: white;
		padding: 0.25rem 0.75rem;
		border-radius: 20px;
		font-size: 0.85rem;
		font-weight: bold;
	}

	.status {
		font-size: 1.2rem;
	}

	.btn-delete {
		padding: 0.5rem 0.75rem;
		background: #dc3545;
		min-width: auto;
	}

	.btn-delete:hover {
		background: #c82333;
	}

	.empty-message {
		text-align: center;
		color: #999;
		font-style: italic;
		padding: 2rem;
	}

	.loading {
		text-align: center;
		color: #667eea;
		font-size: 1.2rem;
		padding: 2rem;
	}

	.error {
		text-align: center;
		color: #dc3545;
		padding: 2rem;
	}

	.api-task-item.completed {
		background: #e8f5e9;
	}

	input[type='checkbox'] {
		width: 20px;
		height: 20px;
		cursor: pointer;
	}

	/* 🆕 Estilos para tarjetas de usuarios */
	.users-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
		gap: 1.5rem;
		margin-top: 1rem;
	}

	.user-card {
		background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
		border-radius: 12px;
		padding: 1.5rem;
		display: flex;
		flex-direction: column;
		align-items: center;
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
		transition: transform 0.3s, box-shadow 0.3s;
	}

	.user-card:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
	}

	.user-photo {
		width: 100px;
		height: 100px;
		border-radius: 50%;
		border: 4px solid white;
		margin-bottom: 1rem;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
	}

	.user-info {
		text-align: center;
		width: 100%;
	}

	.user-name {
		font-size: 1.3rem;
		font-weight: bold;
		color: #333;
		margin: 0 0 0.75rem 0;
	}

	.user-detail {
		margin: 0.4rem 0;
		color: #555;
		font-size: 0.9rem;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}
</style>
