<svelte:head>
	<title>Solaya</title>
	<meta name="description" content="Transform real-world objects into high-fidelity 3D models." />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
</svelte:head>

<div class="min-h-dvh bg-[#5c5c5c] flex items-start justify-center font-['Inter',sans-serif]">
	<div class="w-full max-w-[430px] min-h-dvh flex flex-col">
		<!-- Main content container with warm yellow background -->
		<div class="flex-1 bg-[#f5e6a8] rounded-b-[32px] p-4 flex flex-col gap-4">
			<!-- Hero Card: Object-to-3D -->
			<div class="relative overflow-hidden rounded-[20px] aspect-[4/5] sm:aspect-[4/3]">
				<img
					src="https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?w=800&q=80&fit=crop"
					alt="White sneaker on wooden stool"
					class="absolute inset-0 w-full h-full object-cover"
				/>
				<div class="absolute inset-0 bg-gradient-to-t from-black/60 via-black/20 to-transparent"></div>
				<div class="absolute bottom-0 left-0 right-0 p-5 flex items-end justify-between gap-4">
					<div>
						<h2 class="text-white text-xl font-semibold leading-tight">Object-to-3D</h2>
						<p class="text-white/80 text-sm mt-1 leading-snug max-w-[200px]">
							Transform real-world objects into high-fidelity 3D models.
						</p>
					</div>
					<button
						class="shrink-0 bg-[#3a3a3a] text-white text-sm font-medium px-5 py-2.5 rounded-full hover:bg-[#4a4a4a] transition-colors"
					>
						Try now
					</button>
				</div>
			</div>

			<!-- Showreel Card: Community Showreel -->
			<div class="relative overflow-hidden rounded-[20px] aspect-[4/5] sm:aspect-[4/3]">
				<img
					src="https://images.unsplash.com/photo-1614179689702-355944cd0918?w=800&q=80&fit=crop"
					alt="Designer handbag"
					class="absolute inset-0 w-full h-full object-cover"
				/>
				<div class="absolute inset-0 bg-gradient-to-t from-black/60 via-black/20 to-transparent"></div>
				<div class="absolute bottom-0 left-0 right-0 p-5">
					<h2 class="text-white text-xl font-semibold leading-tight">Community Showreel</h2>
					<p class="text-white/80 text-sm mt-1 leading-snug">
						Real objects, real scans, real-world inspiration.
					</p>
				</div>
			</div>

			<!-- Gallery Row (wider screens) -->
			<div class="hidden sm:grid grid-cols-2 gap-4">
				<div class="relative overflow-hidden rounded-[20px] aspect-square">
					<img
						src="https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=400&q=80&fit=crop"
						alt="Dark handbag"
						class="absolute inset-0 w-full h-full object-cover"
					/>
				</div>
				<div class="relative overflow-hidden rounded-[20px] aspect-square">
					<img
						src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400&q=80&fit=crop"
						alt="Sneaker"
						class="absolute inset-0 w-full h-full object-cover"
					/>
				</div>
			</div>
		</div>

		<!-- Sign in button -->
		<div class="p-4 pt-3">
			<button
				class="w-full bg-[#3a3a3a] text-white text-base font-medium py-4 rounded-full hover:bg-[#4a4a4a] transition-colors"
			>
				Sign in
			</button>
		</div>
	</div>
</div>
