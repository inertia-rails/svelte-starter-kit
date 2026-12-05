<script lang="ts">
  import { Link, inertia, page } from "@inertiajs/svelte"
  import { BookOpen, Folder, LayoutGrid, Menu, Search } from "@lucide/svelte"

  import AppLogoIcon from "@/components/app-logo-icon.svelte"
  import AppLogo from "@/components/app-logo.svelte"
  import Breadcrumbs from "@/components/breadcrumbs.svelte"
  import TeamSwitcher from "@/components/team-switcher.svelte"
  import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar"
  import { Button } from "@/components/ui/button"
  import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuTrigger,
  } from "@/components/ui/dropdown-menu"
  import * as NavigationMenu from "@/components/ui/navigation-menu"
  import { navigationMenuTriggerStyle } from "@/components/ui/navigation-menu/navigation-menu-trigger.svelte"
  import {
    Sheet,
    SheetContent,
    SheetHeader,
    SheetTitle,
    SheetTrigger,
  } from "@/components/ui/sheet"
  import {
    Tooltip,
    TooltipContent,
    TooltipProvider,
    TooltipTrigger,
  } from "@/components/ui/tooltip"
  import UserMenuContent from "@/components/user-menu-content.svelte"
  import { dashboardRoute } from "@/lib/dashboard-route"
  import { getInitials } from "@/runes/use-initials"
  import type { BreadcrumbItem, NavItem } from "@/types"

  interface Props {
    breadcrumbs?: BreadcrumbItem[]
  }

  let { breadcrumbs = [] }: Props = $props()

  const auth = $derived(page.props.auth)

  const isCurrentRoute = $derived((url: string) => page.url === url)

  const activeItemStyles = $derived((url: string) =>
    isCurrentRoute(url)
      ? "text-neutral-900 dark:bg-neutral-800 dark:text-neutral-100"
      : "",
  )

  const dashboardUrl = $derived(dashboardRoute(page.props.current_team).url)

  const mainNavItems = $derived<NavItem[]>([
    {
      title: "Dashboard",
      href: dashboardUrl,
      icon: LayoutGrid,
    },
  ])

  const rightNavItems: NavItem[] = [
    {
      title: "Repository",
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

<div>
  <div class="border-sidebar-border/80 border-b">
    <div class="mx-auto flex h-16 items-center px-4 md:max-w-7xl">
      <!-- Mobile Menu -->
      <div class="lg:hidden">
        <Sheet>
          <SheetTrigger>
            <Button variant="ghost" size="icon" class="mr-2 h-9 w-9">
              <Menu class="h-5 w-5" />
            </Button>
          </SheetTrigger>
          <SheetContent side="left" class="w-[300px] p-6">
            <SheetTitle class="sr-only">Navigation Menu</SheetTitle>
            <SheetHeader class="flex justify-start text-left">
              <AppLogoIcon
                class="size-6 fill-current text-black dark:text-white"
              />
            </SheetHeader>
            <div
              class="flex h-full flex-1 flex-col justify-between space-y-4 py-6"
            >
              <nav class="-mx-3 space-y-1">
                {#each mainNavItems as item (item.title)}
                  <a
                    href={item.href}
                    use:inertia
                    class="hover:bg-accent flex items-center gap-x-3 rounded-lg px-3 py-2 text-sm font-medium {activeItemStyles(
                      item.href,
                    )}"
                  >
                    {#if item.icon}
                      <item.icon class="h-5 w-5" />
                    {/if}
                    {item.title}
                  </a>
                {/each}
              </nav>
              <div class="flex flex-col space-y-4">
                {#each rightNavItems as item (item.title)}
                  <a
                    href={item.href}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex items-center space-x-2 text-sm font-medium"
                  >
                    {#if item.icon}
                      <item.icon class="h-5 w-5" />
                    {/if}
                    <span>{item.title}</span>
                  </a>
                {/each}
              </div>
            </div>
          </SheetContent>
        </Sheet>
      </div>

      <Link href={dashboardUrl} class="flex items-center gap-x-2">
        <AppLogo />
      </Link>

      <!-- Desktop Menu -->
      <div class="hidden h-full lg:flex lg:flex-1">
        <NavigationMenu.Root class="ml-10 flex h-full items-stretch">
          <NavigationMenu.List class="flex h-full items-stretch space-x-2">
            {#each mainNavItems as item, index (index)}
              <NavigationMenu.Item class="relative flex h-full items-center">
                <a
                  class="{navigationMenuTriggerStyle()} {activeItemStyles(
                    item.href,
                  )} h-9 cursor-pointer px-3"
                  href={item.href}
                  use:inertia
                >
                  {#if item.icon}
                    <item.icon class="mr-2 h-4 w-4" />
                  {/if}
                  {item.title}
                </a>
                {#if isCurrentRoute(item.href)}
                  <div
                    class="absolute bottom-0 left-0 h-0.5 w-full translate-y-px bg-black dark:bg-white"
                  ></div>
                {/if}
              </NavigationMenu.Item>
            {/each}
          </NavigationMenu.List>
        </NavigationMenu.Root>
      </div>

      <div class="ml-auto flex items-center space-x-2">
        <div class="relative flex items-center space-x-1">
          <Button
            variant="ghost"
            size="icon"
            class="group h-9 w-9 cursor-pointer"
          >
            <Search class="size-5 opacity-80 group-hover:opacity-100" />
          </Button>

          <div class="hidden space-x-1 lg:flex">
            {#each rightNavItems as item (item.title)}
              <TooltipProvider delayDuration={0}>
                <Tooltip>
                  <TooltipTrigger>
                    <Button
                      variant="ghost"
                      size="icon"
                      class="group h-9 w-9 cursor-pointer"
                      href={item.href}
                      target="_blank"
                      rel="noopener noreferrer"
                    >
                      <span class="sr-only">{item.title}</span>
                      <item.icon
                        class="size-5 opacity-80 group-hover:opacity-100"
                      />
                    </Button>
                  </TooltipTrigger>
                  <TooltipContent>
                    <p>{item.title}</p>
                  </TooltipContent>
                </Tooltip>
              </TooltipProvider>
            {/each}
          </div>
        </div>

        <DropdownMenu>
          <DropdownMenuTrigger>
            <Button
              variant="ghost"
              size="icon"
              class="focus-within:ring-primary relative size-10 w-auto rounded-full p-1 focus-within:ring-2"
            >
              <Avatar class="size-8 overflow-hidden rounded-full">
                {#if auth.user.avatar}
                  <AvatarImage src={auth.user.avatar} alt={auth.user.name} />
                {/if}
                <AvatarFallback
                  class="rounded-lg bg-neutral-200 font-semibold text-black dark:bg-neutral-700 dark:text-white"
                >
                  {getInitials(auth.user?.name)}
                </AvatarFallback>
              </Avatar>
            </Button>
          </DropdownMenuTrigger>
          <DropdownMenuContent align="end" class="w-56">
            <UserMenuContent {auth} />
          </DropdownMenuContent>
        </DropdownMenu>

        <TeamSwitcher inHeader />
      </div>
    </div>
  </div>

  {#if breadcrumbs.length > 1}
    <div class="border-sidebar-border/70 flex w-full border-b">
      <div
        class="mx-auto flex h-12 w-full items-center justify-start px-4 text-neutral-500 md:max-w-7xl"
      >
        <Breadcrumbs {breadcrumbs} />
      </div>
    </div>
  {/if}
</div>
