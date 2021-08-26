<template>
  <!-- Group -->
  <!-- torusstatus V5 -->
  <VExpansionPanel>
    <VExpansionPanelHeader expand-icon="$subgroup">
      <div
        class="d-flex"
        :style="{ alignItems: 'center' }"
      >
        <div class="group-header font-weight-bold text-left">
          {{ group.name }}
        </div>
        <div
          class="py-1 px-3 ml-auto torus-font-3 font-weight-bold"
          :class="{ 'operational' : group.status === 'Operational', 'degraded': group.status === 'Degraded', 'partial-outage': group.status === 'Partial Outage','major-outage': group.status === 'Major Outage'}"
        >
          {{ group.status }}
        </div>
      </div>
    </VExpansionPanelHeader>
    <VExpansionPanelContent>
      <div
        v-show="isLoading"
        class="pt-3"
      >
        <VueSimpleSpinner size="medium" />
      </div>
      <div
        v-show="!isLoading"
        class="row py-4 mb-n4"
      >
        <div
          v-for="(service, index) in $store.getters.servicesInGroup(group.id)"
          :key="index"
          class="col-sm-12 col-lg-4"
        >
          <Service
            :service="service"
            :groupid="group.id"
            @finishload="finishLoad"
          />
        </div>
      </div>
    </VExpansionPanelContent>
  </VExpansionPanel>
</template>

<script>
import Service from './Service';
import VueSimpleSpinner from 'vue-simple-spinner';

export default {
    name: 'Group',
    components: {
        Service,
        VueSimpleSpinner,
    },
    props: {
        group: {
            type: Object,
            default: () => {}
        },
    },
    data () {
        return {
            isLoading: true,
            readyServices : 0
        };
    },
    computed: {
        length () {
            return this.$store.getters.servicesInGroup(this.group.id).length;
        }
    },
    methods: {
        finishLoad () {
            this.readyServices ++;
            if (this.length === this.readyServices) {
                this.isLoading = false;
            }
        }
    }
};
</script>

<style scoped>
.badge {
    background: #2dcc70;
    border-radius: 3px;
}
.operational {
  color: #30CCA4;
}
.degraded{
  color: #B7B8BD;
}
.partial-outage {
  color: #FBC94A;
}
.major-outage {
  color: #FB4A61;
}

/* Panel */
.v-expansion-panel:not(:first-child) {
  margin-top: 16px;
}
.v-expansion-panel:not(:first-child):after {
  border-top: 0;
}
.v-expansion-panel--active+.v-expansion-panel {
  margin-top: 64px;
}
.v-expansion-panel-header {
  background: #FFFFFF;
  border: 0;
  box-sizing: border-box;
  box-shadow: 0px 14px 28px rgba(3, 100, 255, 0.06);
  border-radius: 6px;
}
button:focus {
    outline: none;
}
</style>
