<script lang="ts">
	import * as Sidebar from '$lib/components/ui/sidebar/index.js';
	import { Button } from '$lib/components/ui/button';
	import { HomeIcon, Users, Settings, LogOut, Blocks } from '@lucide/svelte';

	const sidebar = Sidebar.useSidebar();
	const menuGroups = [
		{
			label: 'Main',
			items: [
				{ label: 'Dashboard', href: '/', icon: HomeIcon },
				{ label: 'Users', href: '/users', icon: Users },
				{ label: 'Settings', href: '/settings', icon: Settings }
			]
		},
		{
			label: 'Account',
			items: [
				{ label: 'Logout', href: '/logout', icon: LogOut, class: 'text-red-500 hover:text-red-600' }
			]
		}
	];
</script>

<Sidebar.Root collapsible="icon">
	<Sidebar.Header>
		<Button variant="ghost" class="w-full justify-start">
			<Blocks class="h-6 w-6" />
			<span class="ml-2">
				<span class="text-xl font-bold" class:hidden={sidebar.state === 'collapsed'}>
					Travel Guide
				</span>
			</span>
		</Button>
	</Sidebar.Header>

	<Sidebar.Content>
		{#each menuGroups as group}
			<Sidebar.Group>
				<Sidebar.GroupLabel class="">
					{group.label}
				</Sidebar.GroupLabel>
				<Sidebar.GroupContent class="flex flex-col gap-2">
					{#each group.items as item}
						<a href={item.href}>
							<Button variant="ghost" class="w-full justify-start">
								<svelte:component this={item.icon} class="h-4 w-4" />
								<span class="ml-2">{item.label}</span>
							</Button>
						</a>
					{/each}
				</Sidebar.GroupContent>
			</Sidebar.Group>
		{/each}
	</Sidebar.Content>

	<Sidebar.Footer hidden={sidebar.state === 'collapsed'}>
		<div class="px-2 py-4 text-sm opacity-70">© 2025 TravelGuide</div>
	</Sidebar.Footer>
</Sidebar.Root>
