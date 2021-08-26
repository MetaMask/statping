<template>
  <!-- Status Bar -->
  <!-- torusstatus V5 -->
  <VTooltip top>
    <template #activator="{ on }">
      <div
        class="flex-fill service_day"
        :class="{'major-outage': uptime <= 25, 'partial-outage': uptime > 25 && uptime <= 50, 'degraded': uptime > 50 && uptime < 90, 'operational': uptime >= 90}"
        v-on="on"
      />
    </template>
    <div
      class="mb-1"
    >
      <div class="tooltip-title text-body-2 font-weight-bold mb-1">
        {{ title }}
      </div>
      <slot name="description">
        <div class="text-caption">
          {{ getStatusText }}
        </div>
      </slot>
    </div>
  </VTooltip>
</template>

<script>
export default {
    name: 'StatusBar',
    props: {
        title: {
            type: String,
            required: true
        },
        amount: {
            type: Number,
            required: true
        },
        uptime: {
            type: Number,
            required: true
        }
    },
    computed: {
        getStatusText () {
            if (this.uptime >= 90) {
                return 'No downtime recorded on this day.';
            }

            if (this.uptime >= 50 && this.uptime < 90) {
                return 'The service was degraded with ' + this.amount + ' failures.';
            }

            if (this.uptime > 25 && this.uptime < 50) {
                return 'A partial outage was reported with ' + this.amount + ' failures.';
            }

            if (this.uptime < 25) {
                return 'A major outage was reported with ' + this.amount + ' failures.';
            }

            return '';
        }
    }
};
</script>

<style lang="scss" scoped>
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
  color: black;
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
.operational {
  background-color: #30CCA4;
}
.degraded{
  background-color: #B7B8BD;
}
.partial-outage {
  background-color: #FBC94A;
}
.major-outage {
  background-color: #FB4A61;
}
</style>
