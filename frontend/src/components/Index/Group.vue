<template>
  <!-- Group -->
  <!-- torusstatus V5 -->
  <div class="col-12 full-col-12">
    <VExpansionPanelHeader>
      {{ group.name }}
      <span
        class="py-1 px-3 ml-auto float-right"
        :class="{ 'operational' : group.status === 'Operational', 'degraded': group.status === 'Degraded', 'partial-outage': group.status === 'Partial Outage','major-outage': group.status === 'Major Outage'}"
      >
        {{ group.status }}
      </span>
    </VExpansionPanelHeader>
    <VExpansionPanelContent>
      <div
        class="row"
        :style=" isLoading? 'display:none' : ''"
      >
        <div
          v-for="(service, index) in $store.getters.servicesInGroup(group.id)"
          :key="index"
          class="col-sm-12 col-lg-4 mb-4"
        >
          <Service
            :service="service"
            :groupid="group.id"
            @finishload="finishLoad"
          />
        </div>
      </div>
      <div :style=" isLoading? '' : 'display:none'">
        <template>
          <VueSimpleSpinner size="small" />
        </template>
      </div>
    </VExpansionPanelContent>
  </div>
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
.torus-service {
    background: #ffffff;
    border: 1px solid #f2f2f2;
    box-sizing: border-box;
    box-shadow: 0px 14px 28px rgba(46, 91, 255, 0.06);
    border-radius: 6px;
}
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
</style>
