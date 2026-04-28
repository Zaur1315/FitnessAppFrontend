<template>
  <div class="container-scroller">
    <LayoutAppSidebar />

    <div class="container-fluid page-body-wrapper">
      <LayoutAppHeader />

      <div class="main-panel">
        <div class="content-wrapper">
          <slot />
        </div>

        <LayoutAppFooter />
      </div>
    </div>
  </div>
</template>