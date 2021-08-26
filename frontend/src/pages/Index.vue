<template>
  <div class="container index_container">
    <Header />

    <!-- Overall system status -->
    <!-- torusstatus V5 -->
    <VAlert
      v-if="$store.getters.isSystemFullyOperational"
      class="alert-success"
      :class="$vuetify.breakpoint.xsOnly ? 'mx-3' : ''"
      type="success"
    >
      <span class="torus-font-3 font-weight-bold">
        All Systems Operational
      </span>
    </VAlert>

    <div class="col-12 full-col-12">
      <MessageBlock
        v-for="message in messages"
        :key="message.id"
        :message="message"
      />
    </div>

    <!-- Groups -->
    <!-- torusstatus V5 -->
    <div :class="$vuetify.breakpoint.xsOnly ? 'mx-3' : ''">
      <VExpansionPanels>
        <Group
          v-for="group in groups"
          :key="group.id"
          :group="group"
        />
      </VExpansionPanels>
    </div>
  </div>
</template>

<script>

const Group = () => import('@/components/Index/Group');
const Header = () => import('@/components/Index/Header');
const MessageBlock = () => import('@/components/Index/MessageBlock');

export default {
    name: 'Index',
    components: {
        MessageBlock,
        Header,
        Group
    },
    data () {
        return {
            logged_in: false,
        };
    },
    computed: {
        loading_text () {
            if (this.$store.getters.groups.length === 0) {
                return 'Loading Groups';
            } else if (this.$store.getters.services.length === 0) {
                return 'Loading Services';
            } else if (this.$store.getters.messages == null) {
                return 'Loading Announcements';
            }

            return '';
        },
        loaded () {
            return this.$store.getters.services.length !== 0;
        },
        core () {
            return this.$store.getters.core;
        },
        messages () {
            return this.$store.getters.messages.filter(
                (m) => this.inRange(m) && m.service === 0
            );
        },
        groups () {
            return this.$store.getters.groupsInOrder;
        },
    },
    async mounted () {
        window.$crisp = [];
        window.CRISP_WEBSITE_ID = 'b1ae36a2-c9d5-4554-9db8-b28aeb8ddf4e';

        (function () {
            const d = document;
            const s = d.createElement('script');

            s.src = 'https://client.crisp.chat/l.js';
            s.async = 1;
            d.getElementsByTagName('head')[0].appendChild(s);
        })();
    },
    methods: {
        async checkLogin () {
            const token = this.$cookies.get('statping_auth');
            if (!token) {
                this.$store.commit('setLoggedIn', false);
                return;
            }
            try {
                const jwt = await Api.check_token(token);
                this.$store.commit('setAdmin', jwt.admin);
                if (jwt.username) {
                    this.$store.commit('setLoggedIn', true);
                }
            } catch (e) {
                console.error(e);
            }
        },
        inRange (message) {
            return this.isBetween(
                this.now(),
                message.start_on,
                message.start_on === message.end_on
                    ? this.maxDate().toISOString()
                    : message.end_on
            );
        },
    },
};
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.container {
    box-shadow: none !important;
    font-family: Roboto,-apple-system,BlinkMacSystemFont,"Segoe UI","Helvetica Neue",Arial,"Noto Sans",sans-serif,"Apple Color Emoji","Segoe UI Emoji","Segoe UI Symbol","Noto Color Emoji";
}
.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to /* .fade-leave-active below version 2.1.8 */ {
    opacity: 0;
}

.v-alert.alert-success {
    background: #FFFFFF;
    border: 1px solid #2DCC70;
    box-sizing: border-box;
    box-shadow: 0px 14px 28px rgba(46, 91, 255, 0.06);
    border-radius: 6px;
    padding-left: 16px 20px;
}

.v-alert.alert-success ::v-deep .v-alert__content {
    padding-left: 16px;
    color: #0F1222;
}
.v-alert.alert-success ::v-deep .v-icon {
    color: #2DCC70;
}

/* Panels */
.theme--light.v-expansion-panels .v-expansion-panel {
    background-color: #F4F4F4;
    border: 1px solid #F4F4F4;
    box-sizing: border-box;
    border-radius: 6px;
}
.theme--light.v-expansion-panels .v-expansion-panel::before {
    box-shadow: none;
}
</style>
