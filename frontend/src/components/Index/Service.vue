<template>
  <!-- Service -->
  <!-- torusstatus V5 -->
  <div
    class="torus-service p-4"
  >
    <div class="d-flex">
      <router-link
        class="no-decoration font-2 font-weight-bold"
        :to="serviceLink(service)"
      >
        {{ service.name }}
      </router-link>
      <span
        class="ml-auto font-1 font-weight-bold"
        :class="{ 'operational' : service.status === 'Online', 'degraded': service.status === 'Degraded', 'partial-outage': service.status === 'Partial Outage','major-outage': service.status === 'Major Outage'}"
      >
        {{ service.status }}
      </span>
    </div>
    <div class="d-flex mt-2">
      <StatusBar
        v-for="(d, index) in failureData"
        :key="index"
        :amount="d.amount"
        :uptime="d.uptime"
        :title="d.date.toLocaleDateString('en-UK', { year: 'numeric', month: 'short', day: 'numeric' })"
      />
    </div>
    <div class="row">
      <div class="col-6 text-left service_note text-muted">
        30 Days Ago
      </div>
      <div class="col-6 text-right service_note text-muted">
        Today
      </div>
    </div>
    <div class="d-flex mt-1">
      <div
        class="text-left service_note_2"
        :class="{'text-muted': service.online, 'text-danger': !service.online}"
      >
        {{ service_txt }}
      </div>
      <div class="ml-auto text-right service_note_2">
        {{ service.online_30_days }}% uptime
      </div>
    </div>
  </div>
</template>

<script>
import Api from '../../API';
import StatusBar from './StatusBar';

export default {
    name: 'Group',
    components: {
        StatusBar
    },
    props: {
        service: {
            type: Object,
            required: true
        },
        groupid: {
            type: Number,
            required: true
        }
    },
    data () {
        return {
            failureData: [],
            isLoading: true
        };
    },
    computed: {
        service_txt () {
            return this.smallText(this.service);
        },
        failures () {
            return this.failureData;
        }
    },
    async mounted () {
        await this.lastDaysFailures();
        this.$emit('finishload', '');
    },
    methods: {
        async lastDaysFailures () {
            const start = this.nowSubtract(86400 * 30);
            const data = await Api.service_uptime_data(this.service.id, this.toUnix(start), this.toUnix(this.endToday()), '24h');
            data.forEach((d) => {
                const date = this.parseISO(d.timeframe);
                this.failureData.push({ month: 1, day: date.getDate(), amount: d.amount, date: date, uptime: d.uptime });
            });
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
.service_day {
  height: 50px;
}
.service_note {
  font-size: 0.625rem;
}
.service_note_2 {
  font-size: 0.75rem;
}
.mini_success {
  background-color: #48d337;
}
.mini_error{
  background-color: #ffca46;
}
.v-tooltip__content {
  background: #ffffff;
  border: 1px solid #f1f2f6;
  box-sizing: border-box;
  box-shadow: 0px 14px 28px rgba(46, 91, 255, 0.06);
  border-radius: 6px;
  padding: 18px;
  max-width: 320px;
  opacity: 1 !important;
  color: #a2a5b5;
}
.tooltip-title {
  color: var(--v-text2-base);;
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