<template>
  <b-navbar :sticky="true" toggleable="lg" type="light" variant="light">
    <b-navbar-brand class="brand">
      <!-- <span class="beta" v-html="$t('app-vue-navigation-created-by')"></span> -->
      <a
        href="https://citizenscience.ch"
        class="home-link home-link-platform"
        target="_blank"
      >
        <img
          alt="Citizen Science Zurich"
          class="brand-logo"
          src="@/assets/img/logo_en.svg"
        />
      </a>
    </b-navbar-brand>

    <b-navbar-toggle target="nav-collapse"></b-navbar-toggle>

    <b-collapse id="nav-collapse" is-nav>
      <b-navbar-nav class="menu-header ml-auto">
        <b-nav-item :to="{ name: 'discover' }" exact-active-class="active">{{
          $t("app-vue-navigation-discover")
        }}</b-nav-item>
        <b-nav-item
          v-if="showMyProjects"
          :to="{ name: 'profile' }"
          exact-active-class="active"
        >
          My projects
        </b-nav-item>
        
      </b-navbar-nav>

      <!-- TODO: Remove v-if="false" here below when multiple languages are implemented -->
      <b-navbar-nav v-if="false">
        <b-nav-item-dropdown id="dropdownLang" right>
          <template slot="button-content">
            {{ this.$i18n.locale }}
          </template>
          <b-dropdown-item
            v-for="lang in languages"
            :to="'/' + lang + $route.path.substring(3)"
            :key="lang"
            >{{ lang.toUpperCase() }}</b-dropdown-item
          >
        </b-nav-item-dropdown>
      </b-navbar-nav>

      <b-navbar-nav>
        <b-nav-item v-if="!userLogged" :to="{ name: 'login' }">{{
          $t("app-vue-navigation-login")
        }}</b-nav-item>

        <b-nav-item-dropdown v-else right>
          <template slot="button-content">
            <b-img
              v-if="avatarUrl"
              height="32"
              width="32"
              rounded="circle"
              :src="avatarUrl"
            ></b-img>
            <b-img
              v-else
              height="32"
              width="32"
              rounded="circle"
              :src="defaultImage"
            ></b-img
            >&ensp;
            {{ userProfile.name }}
          </template>
          <b-dropdown-item :to="{ name: 'profile' }">{{
            $t("app-vue-profile")
          }}</b-dropdown-item>
          <b-dropdown-item :to="{ name: 'project.builder.name' }">{{
            $t("home-create-a-project")
          }}</b-dropdown-item>
          <b-dropdown-item :to="{ name: 'logout' }">{{
            $t("app-vue-navigation-logout")
          }}</b-dropdown-item>
        </b-nav-item-dropdown>
      </b-navbar-nav>
    </b-collapse>
  </b-navbar>
</template>

<script>
import { mapState } from "vuex";
import { i18n } from "../i18n";
import settings from "../store/modules/settings";
export default {
  name: "Header",
  data: () => {
    return {
      defaultImage: require("@/assets/graphic-community.png")
    };
  },
  props: {
    languages: {
      type: Array,
      default: function() {
        return ["en", "de"];
      }
    }
  },
  watch: {
    language(to) {
      i18n.locale = to;
      this.$router.push(this.$route.path.substring(3));
    }
  },
  computed: {
    ...mapState({
      userLogged: state => state.user.logged,
      userProfile: state => state.user.infos,
      screenSize: state => state.settings.screenSize
    }),
    ...mapState('user', {
      draftProjects: state => state.draftProjects,
      contributedProjects: state => state.contributedProjects,
      publishedProjects: state => state.publishedProjects
    }),
    showMyProjects() {
      if (!this.userLogged) return false;
      const total = this.draftProjects.length + this.contributedProjects.length + this.publishedProjects.length;
      return total > 0;
    },
    howToUrl() {
      return true // process.env.VUE_APP_TUTORIALS_URL || null;
    },
    avatarUrl() {
      const au = this.userProfile
        ? this.userProfile.info
          ? this.userProfile.info.avatar_url
          : null
        : null;
      return au;
    },
    isTools() {
      return false;
    },
    isSmallScreen() {
      // this number is defined for vue Bootsrap for screen smaller than large
      // when the navbar collapse
      return this.screenSize < 992;
    }
  },

};
</script>

<style lang="scss">
@import "@/styles/themes.scss";
@import "@/styles/variables.scss";

#dropdownLang > ul {
  min-width: 1rem;
}
.menu-header {
  width: 100%;
  justify-content: center;
  .nav-link {
    font-size: 1.0rem !important;
  }
  a:visited {
    color: $color-black;
  }
  a:active {
    color: white;
  }
  .active {
    font-weight: bold;
    color: $color-primary !important;
    background-color: transparent !important;
  }
}

.howto-link {
  white-space: nowrap;
  display: inline-flex;
  align-items: center;
}
.howto-link i {
  line-height: 1;
}

.brand {
  display: flex;
  align-self: flex-start;
  padding-inline-start: 4px;
  // .beta {
  //   margin-inline: 2px 6px;
  //   font-size: $font-size-mini;
  //   line-height: 100%;
  //   // text-transform: uppercase;
  //   font-weight: 700;
  //   padding: 2px;
  //   text-align: left;
  //   align-items: center;
  //   display: flex;
  // }
}

.loginBtn {
  padding: 0 8px;
  height: 42px;
  margin: 14px;
  font-size: 13px;
  border: 1px solid #231f20;
  color: #c5202e;
  border-radius: 6px;
  outline: none;
  cursor: pointer;
  text-transform: uppercase;
  background: none;
}

@media only screen and (min-width: $viewport-tablet-portrait) {
  .brand {
    .beta {
      font-size: $font-size-small;
    }
  }
}
</style>
