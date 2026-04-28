<template>
  <nav class="navbar p-0 fixed-top d-flex flex-row">
    <div class="navbar-brand-wrapper d-flex d-lg-none align-items-center justify-content-center">
      <NuxtLink class="navbar-brand brand-logo-mini" to="/dashboard">
        <span class="text-white fw-bold">F</span>
      </NuxtLink>
    </div>

    <div class="navbar-menu-wrapper flex-grow d-flex align-items-stretch">
      <button class="navbar-toggler navbar-toggler align-self-center" type="button">
        <span class="mdi mdi-menu"></span>
      </button>

      <ul class="navbar-nav w-100">
        <li class="nav-item w-100">
          <form class="nav-link mt-2 mt-md-0 d-none d-lg-flex search">
            <input type="text" class="form-control" placeholder="Search food, workouts..." />
          </form>
        </li>
      </ul>

      <ul class="navbar-nav navbar-nav-right">
        <li class="nav-item dropdown border-left">
          <a
            id="notificationDropdown"
            class="nav-link count-indicator dropdown-toggle"
            href="#"
            data-bs-toggle="dropdown"
          >
            <i class="mdi mdi-bell"></i>
            <span class="count bg-danger"></span>
          </a>

          <div class="dropdown-menu dropdown-menu-end navbar-dropdown preview-list">
            <h6 class="p-3 mb-0">Notifications</h6>
            <div class="dropdown-divider"></div>

            <a class="dropdown-item preview-item">
              <div class="preview-thumbnail">
                <div class="preview-icon bg-dark rounded-circle">
                  <i class="mdi mdi-food-apple text-success"></i>
                </div>
              </div>
              <div class="preview-item-content">
                <p class="preview-subject mb-1">Nutrition goal</p>
                <p class="text-muted ellipsis mb-0">Your daily target is ready</p>
              </div>
            </a>
          </div>
        </li>

        <li class="nav-item dropdown">
          <a id="profileDropdown" class="nav-link" href="#" data-bs-toggle="dropdown">
            <div class="navbar-profile">
              <i class="mdi mdi-account-circle text-white fs-3"></i>
              <p class="mb-0 d-none d-sm-block navbar-profile-name">User</p>
              <i class="mdi mdi-menu-down d-none d-sm-block"></i>
            </div>
          </a>

          <div class="dropdown-menu dropdown-menu-end navbar-dropdown preview-list">
            <h6 class="p-3 mb-0">Profile</h6>
            <div class="dropdown-divider"></div>

            <NuxtLink class="dropdown-item preview-item" to="/profile">
              <div class="preview-thumbnail">
                <div class="preview-icon bg-dark rounded-circle">
                  <i class="mdi mdi-account text-success"></i>
                </div>
              </div>
              <div class="preview-item-content">
                <p class="preview-subject mb-1">My Profile</p>
              </div>
            </NuxtLink>

            <div class="dropdown-divider"></div>

            <button class="dropdown-item preview-item" type="button" @click="logout">
              <div class="preview-thumbnail">
                <div class="preview-icon bg-dark rounded-circle">
                  <i class="mdi mdi-logout text-danger"></i>
                </div>
              </div>
              <div class="preview-item-content">
                <p class="preview-subject mb-1">Log out</p>
              </div>
            </button>
          </div>
        </li>
      </ul>
    </div>
  </nav>
</template>

<script setup lang="ts">
const logout = async (): Promise<void> => {
  localStorage.removeItem('access_token')
  await navigateTo('/auth/login')
}
</script>