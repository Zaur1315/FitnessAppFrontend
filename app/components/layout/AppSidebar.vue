<template>
  <nav id="sidebar" class="sidebar sidebar-offcanvas">
    <div class="sidebar-brand-wrapper d-none d-lg-flex align-items-center justify-content-center fixed-top">
      <NuxtLink class="sidebar-brand brand-logo" to="/dashboard">
        <span class="text-white fw-bold">FITNESS</span>
      </NuxtLink>

      <NuxtLink class="sidebar-brand brand-logo-mini" to="/dashboard">
        <span class="text-white fw-bold">F</span>
      </NuxtLink>
    </div>

    <ul class="nav">
      <li class="nav-item profile">
        <div class="profile-desc">
          <div class="profile-pic">
            <div class="count-indicator">
              <!-- <img class="img-xs rounded-circle" src="/images/default-avatar.png" alt="profile" /> -->
              <span class="count bg-success"></span>
            </div>

            <div class="profile-name">
              <h5 class="mb-0 font-weight-normal">User</h5>
              <span>Fitness Member</span>
            </div>
          </div>
        </div>
      </li>

      <li class="nav-item nav-category">
        <span class="nav-link">Navigation</span>
      </li>

      <li class="nav-item menu-items">
        <NuxtLink class="nav-link" to="/dashboard">
          <span class="menu-icon">
            <i class="mdi mdi-speedometer"></i>
          </span>
          <span class="menu-title">Dashboard</span>
        </NuxtLink>
      </li>

      <li class="nav-item menu-items">
        <NuxtLink class="nav-link" to="/profile">
          <span class="menu-icon">
            <i class="mdi mdi-account"></i>
          </span>
          <span class="menu-title">Profile</span>
        </NuxtLink>
      </li>

      <li class="nav-item menu-items">
        <NuxtLink class="nav-link" to="/nutrition">
          <span class="menu-icon">
            <i class="mdi mdi-food-apple"></i>
          </span>
          <span class="menu-title">Nutrition</span>
        </NuxtLink>
      </li>

      <li class="nav-item menu-items">
        <NuxtLink class="nav-link" to="/workouts">
          <span class="menu-icon">
            <i class="mdi mdi-dumbbell"></i>
          </span>
          <span class="menu-title">Workouts</span>
        </NuxtLink>
      </li>
    </ul>
  </nav>
</template>