<template>
  <BOffcanvas
    :model-value="modelValue"
    placement="bottom"
    class="w-100 offcanvas-kit"
    :title="title || 'Pilih Waktu'"
    style="height: fit-content;"
    @update:model-value="$emit('update:modelValue', $event)"
    @shown="onShown"
  >
    <div id="scroll-container" class="scroll-container d-flex align-items-center justify-content-center">
      <!-- Kolom Roda Jam -->
      <div class="wrap-container" ref="wrapScrollHours">
        <ul id="hours" ref="hoursScroll">
          <li
            v-for="(item, index) in hours"
            :key="'h-' + index"
            :class="['wheel-item', getItemClass(index, activeHourIndex)]"
            @click="selectItem('hours', index)"
          >
            <span v-if="!isEditing('hours', index)" class="item">{{ item }}</span>
            <InputText
              v-else
              v-model="editableValue"
              @input="handleInput('hours')"
              @blur="saveEdit('hours', index)"
              @keyup.enter="saveEdit('hours', index)"
            />
          </li>
        </ul>
      </div>

      <!-- Separator Titik Dua (Sejajar presisi di tengah vertikal) -->
      <p class="time-separator mb-0"><b>:</b></p>

      <!-- Kolom Roda Menit -->
      <div class="wrap-container" ref="wrapScrollMinutes">
        <ul id="minutes" ref="minutesScroll">
          <li
            v-for="(item, index) in minutes"
            :key="'m-' + index"
            :class="['wheel-item', getItemClass(index, activeMinuteIndex)]"
            @click="selectItem('minutes', index)"
          >
            <span v-if="!isEditing('minutes', index)" class="item">{{ item }}</span>
            <InputText
              v-else
              v-model="editableValue"
              @input="handleInput('minutes')"
              @blur="saveEdit('minutes', index)"
              @keyup.enter="saveEdit('minutes', index)"
            />
          </li>
        </ul>
      </div>
    </div>

    <div class="px-3 pb-3">
      <Button
        class="w-100"
        type="primary"
        size="md"
        label="Selesai"
        @click="closeOffcanvas"
      />
    </div>
  </BOffcanvas>
</template>

<script>
  import { BOffcanvas } from 'bootstrap-vue-next';
  import Button from '../Button/Button.vue';
  import InputText from './InputText.vue';

  export default {
    name: 'InputTimePicker',
    components: {
      BOffcanvas,
      Button,
      InputText,
    },
    props: {
      modelValue: {
        type: Boolean,
        default: false,
      },
      title: {
        type: String,
        default: 'Pilih Waktu',
      },
      defaultHour: {
        type: String,
        default: '23',
      },
      defaultMinute: {
        type: String,
        default: '50',
      },
    },
    emits: ['update:modelValue', 'activeTime'],
    data() {
      return {
        hours: [
          '23', '00', '01', '02', '03', '04', '05', '06', '07', '08', '09', '10', '11', '12', '13', '14', '15',
          '16', '17', '18', '19', '20', '21', '22', '23', '00', '01'
        ],
        minutes: [
          '58', '59', '00', '01', '02', '03', '04', '05', '06', '07', '08', '09',
          '10', '11', '12', '13', '14', '15', '16', '17', '18', '19', '20', '21', '22', '23',
          '24', '25', '26', '27', '28', '29', '30', '31', '32', '33', '34', '35', '36', '37', '38', '39', '40',
          '41', '42', '43', '44', '45', '46', '47', '48', '49', '50', '51', '52', '53', '54', '55', '56', '57',
          '58', '59', '00', '01', '02'
        ],
        activeHourIndex: 1,
        activeMinuteIndex: 2,
        hoursOpts: {
          itemCount: null,
          itemHeight: 50,
          items: [],
        },
        minutesOpts: {
          itemCount: null,
          itemHeight: 50,
          items: [],
        },
        editingIndex: null,
        editingList: null,
        editableValue: '',
        snapTimerHours: null,
        snapTimerMinutes: null,
      };
    },
    watch: {
      defaultHour() {
        this.setDefaultValues();
      },
      defaultMinute() {
        this.setDefaultValues();
      },
      modelValue(isOpen) {
        if (isOpen) {
          this.ensureVisibleAndCentered();
        }
      },
    },
    mounted() {
      if (this.modelValue) {
        this.ensureVisibleAndCentered();
      }
    },
    beforeUnmount() {
      if (this.$refs.wrapScrollHours) {
        this.$refs.wrapScrollHours.onscroll = null;
      }
      if (this.$refs.wrapScrollMinutes) {
        this.$refs.wrapScrollMinutes.onscroll = null;
      }
      clearTimeout(this.snapTimerHours);
      clearTimeout(this.snapTimerMinutes);
    },
    methods: {
      onShown() {
        this.ensureVisibleAndCentered();
      },
      ensureVisibleAndCentered() {
        this.$nextTick(() => {
          this.initItems('hours');
          this.initItems('minutes');
          this.setDefaultValues();

          // Attach listeners once positioned
          if (this.$refs.wrapScrollHours) {
            this.$refs.wrapScrollHours.onscroll = () => this.scrollWrap('hours');
          }
          if (this.$refs.wrapScrollMinutes) {
            this.$refs.wrapScrollMinutes.onscroll = () => this.scrollWrap('minutes');
          }
        });

        // Extra fallback to guarantee correct scroll after CSS slide-in animation
        setTimeout(() => {
          this.initItems('hours');
          this.initItems('minutes');
          this.setDefaultValues();
        }, 100);
      },
      closeOffcanvas() {
        this.$emit('update:modelValue', false);
      },
      getItemClass(index, activeIndex) {
        const dist = Math.abs(index - activeIndex);
        if (dist === 0) return 'active dist-0';
        if (dist === 1) return 'dist-1';
        if (dist === 2) return 'dist-2';
        return 'dist-3';
      },
      isEditing(listName, index) {
        return this.editingList === listName && this.editingIndex === index;
      },
      selectItem(listName, index) {
        const isHours = listName === 'hours';
        if ((isHours ? this.activeHourIndex : this.activeMinuteIndex) === index) {
          this.editingList = listName;
          this.editingIndex = index;
          this.editableValue = this[listName][index];
        } else {
          if (isHours) {
            this.activeHourIndex = index;
          } else {
            this.activeMinuteIndex = index;
          }
          this.scrollToActiveItem(listName, true);
          this.emitActiveTime();
        }
      },
      handleInput(listName) {
        const val = String(this.editableValue || '').padStart(2, '0');
        const index = this[listName].indexOf(val);
        if (index !== -1) {
          if (listName === 'hours') {
            this.activeHourIndex = index;
          } else {
            this.activeMinuteIndex = index;
          }
          this.scrollToActiveItem(listName, true);
        }
      },
      saveEdit(listName) {
        if (this.editableValue) {
          const val = String(this.editableValue || '').padStart(2, '0');
          const newIndex = this[listName].indexOf(val);
          if (newIndex !== -1) {
            if (listName === 'hours') {
              this.activeHourIndex = newIndex;
            } else {
              this.activeMinuteIndex = newIndex;
            }
          }
        }
        this.editingList = null;
        this.editingIndex = null;
        this.scrollToActiveItem(listName, true);
        this.emitActiveTime();
      },
      scrollWrap(listName) {
        this.editingList = null;
        this.editingIndex = null;
        const isHours = listName === 'hours';
        const scrollW = this.$refs[isHours ? 'wrapScrollHours' : 'wrapScrollMinutes'];
        if (!scrollW) return;

        const itemHeight = 50;
        const totalItems = this[listName].length;

        // Loop infinite boundaries
        if (scrollW.scrollTop + scrollW.clientHeight >= scrollW.scrollHeight - 5) {
          scrollW.scrollTop = itemHeight;
        } else if (scrollW.scrollTop <= 0) {
          scrollW.scrollTop = scrollW.scrollHeight - scrollW.clientHeight - itemHeight;
        }

        const activeIndex = Math.min(
          totalItems - 1,
          Math.max(0, Math.round(scrollW.scrollTop / itemHeight))
        );

        if (isHours) {
          this.activeHourIndex = activeIndex;
          clearTimeout(this.snapTimerHours);
          this.snapTimerHours = setTimeout(() => {
            this.snapToCenter('hours', activeIndex);
          }, 150);
        } else {
          this.activeMinuteIndex = activeIndex;
          clearTimeout(this.snapTimerMinutes);
          this.snapTimerMinutes = setTimeout(() => {
            this.snapToCenter('minutes', activeIndex);
          }, 150);
        }

        this.emitActiveTime();
      },
      snapToCenter(listName, activeIndex) {
        const isHours = listName === 'hours';
        const scrollW = this.$refs[isHours ? 'wrapScrollHours' : 'wrapScrollMinutes'];
        if (!scrollW) return;
        const targetTop = activeIndex * 50;
        if (Math.abs(scrollW.scrollTop - targetTop) >= 1) {
          scrollW.scrollTo({
            top: targetTop,
            behavior: 'smooth',
          });
        }
      },
      scrollToActiveItem(listName, smooth = false) {
        const isHours = listName === 'hours';
        const scrollW = this.$refs[isHours ? 'wrapScrollHours' : 'wrapScrollMinutes'];
        const activeIndex = isHours ? this.activeHourIndex : this.activeMinuteIndex;
        if (!scrollW) return;

        const targetTop = activeIndex * 50;
        if (smooth && typeof scrollW.scrollTo === 'function') {
          scrollW.scrollTo({
            top: targetTop,
            behavior: 'smooth',
          });
        } else {
          scrollW.scrollTop = targetTop;
        }
      },
      initItems(listName) {
        const isHours = listName === 'hours';
        const scrollUl = this.$refs[isHours ? 'hoursScroll' : 'minutesScroll'];
        const listOpts = this[isHours ? 'hoursOpts' : 'minutesOpts'];
        if (!scrollUl || !listOpts) return;

        listOpts.items = Array.from(scrollUl.querySelectorAll('li'));
        listOpts.itemHeight = 50;
        listOpts.itemCount = listOpts.items.length;
      },
      emitActiveTime() {
        const activeHour = this.hours[this.activeHourIndex] || '00';
        const activeMinute = this.minutes[this.activeMinuteIndex] || '00';
        const formattedTime = `${activeHour}:${String(activeMinute).padStart(2, '0')}`;

        this.$emit('activeTime', {
          activeTime: formattedTime,
        });
      },
      setDefaultValues() {
        const canonicalHour = String(this.defaultHour || '00').padStart(2, '0');
        let hIdx = this.hours.findIndex((h, idx) => idx >= 1 && idx <= 24 && h === canonicalHour);
        if (hIdx === -1) hIdx = this.hours.indexOf(canonicalHour);
        if (hIdx === -1) hIdx = 1;
        this.activeHourIndex = hIdx;

        const canonicalMinute = String(this.defaultMinute || '00').padStart(2, '0');
        let mIdx = this.minutes.findIndex((m, idx) => idx >= 2 && idx <= 61 && m === canonicalMinute);
        if (mIdx === -1) mIdx = this.minutes.indexOf(canonicalMinute);
        if (mIdx === -1) mIdx = 2;
        this.activeMinuteIndex = mIdx;

        this.editableValue = this.hours[this.activeHourIndex];

        this.scrollToActiveItem('hours', false);
        this.scrollToActiveItem('minutes', false);

        this.emitActiveTime();
      },
    },
  };
</script>

<style scoped lang="scss">
  .scroll-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 250px;
    max-height: 250px;
    user-select: none;
    perspective: 800px;
  }

  .wrap-container {
    position: relative;
    height: 250px;
    max-height: 250px;
    width: 125px;
    overflow-y: scroll;
    scroll-snap-type: y mandatory;
    -webkit-overflow-scrolling: touch;
    -webkit-mask-image: -webkit-gradient(
      linear,
      left bottom,
      left top,
      color-stop(0, transparent),
      color-stop(0.18, black),
      color-stop(0.82, black),
      color-stop(1, transparent)
    );

    &::-webkit-scrollbar {
      display: none;
    }
  }

  .wrap-container ul {
    list-style: none;
    position: relative;
    margin: 0;
    padding: 0 0 100px 0;
    top: 100px;
  }

  .wrap-container ul,
  .wrap-container ul li {
    margin: 0;
    text-align: center;
  }

  .wrap-container ul li {
    height: 50px;
    line-height: 50px;
    scroll-snap-align: center;
    scroll-snap-stop: normal;
    overflow: hidden;
    cursor: pointer;
    transition: font-size 0.16s ease, font-weight 0.16s ease, color 0.16s ease, transform 0.16s ease, opacity 0.16s ease;
    transform-origin: center center;

    // Nilai aktif (tengah) - font-weight 800, paling besar & pekat
    &.dist-0 {
      font-size: 1.625rem;
      font-weight: 800;
      color: #0f172a;
      opacity: 1;
      transform: scale(1);

      .group-input {
        padding-left: 1.5rem;
        padding-right: 1.5rem;
      }
    }

    // 1 baris di atas & bawah - font-weight 600, mengecil
    &.dist-1 {
      font-size: 1.25rem;
      font-weight: 600;
      color: #475569;
      opacity: 0.65;
      transform: scale(0.9);
    }

    // 2 baris di atas & bawah - font-weight 500, makin mengecil & pudar
    &.dist-2 {
      font-size: 1.05rem;
      font-weight: 500;
      color: #94a3b8;
      opacity: 0.35;
      transform: scale(0.78);
    }

    // >= 3 baris di kejauhan
    &.dist-3 {
      font-size: 0.9rem;
      font-weight: 400;
      color: #cbd5e1;
      opacity: 0.15;
      transform: scale(0.68);
    }
  }

  .time-separator {
    height: 50px;
    line-height: 50px;
    font-size: 1.625rem;
    font-weight: 800;
    color: #0f172a;
    padding: 0 10px;
    align-self: center;
    user-select: none;
  }
</style>