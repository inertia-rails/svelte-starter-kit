<script lang="ts">
  import { Link, page } from "@inertiajs/svelte"
  import { BookOpen, Folder, LayoutGrid } from "@lucide/svelte"

  import NavFooter from "@/components/nav-footer.svelte"
  import NavMain from "@/components/nav-main.svelte"
  import NavUser from "@/components/nav-user.svelte"
  import TeamSwitcher from "@/components/team-switcher.svelte"
  import {
    Sidebar,
    SidebarContent,
    SidebarFooter,
    SidebarHeader,
    SidebarMenu,
    SidebarMenuButton,
    SidebarMenuItem,
  } from "@/components/ui/sidebar"
  import { dashboardRoute } from "@/lib/dashboard-route"
  import { type NavItem } from "@/types"

  import AppLogo from "./app-logo.svelte"

  const dashboardUrl = $derived(dashboardRoute(page.props.current_team).url)

  const mainNavItems = $derived<NavItem[]>([
    {
      title: "Dashboard",
      href: dashboardUrl,
      icon: LayoutGrid,
    },
  ])

  const footerNavItems: NavItem[] = [
    {
      title: "Github Repo",
      href: "https://github.com/inertia-rails/svelte-starter-kit",
      icon: Folder,
    },
    {
      title: "Documentation",
      href: "https://inertia-rails.dev",
      icon: BookOpen,
    },
  ]
</script>

<Sidebar collapsible="icon" variant="inset">
  <SidebarHeader>
    <SidebarMenu>
      <SidebarMenuItem>
        <SidebarMenuButton size="lg">
          {#snippet child({ props })}
            <Link {...props} href={dashboardUrl}>
              <AppLogo />
            </Link>
          {/snippet}
        </SidebarMenuButton>
      </SidebarMenuItem>
    </SidebarMenu>
    <SidebarMenu>
      <SidebarMenuItem>
        <TeamSwitcher />
      </SidebarMenuItem>
    </SidebarMenu>
  </SidebarHeader>

  <SidebarContent>
    <NavMain items={mainNavItems} />
  </SidebarContent>

  <SidebarFooter>
    <NavFooter items={footerNavItems} />
    <NavUser />
  </SidebarFooter>
</Sidebar>
