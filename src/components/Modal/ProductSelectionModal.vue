<template>
  <ModalBottomSheet
    v-model="isOpen"
    :title="props.title"
    :size="props.size"
    :mode="props.mode"
    :persistent="props.persistent"
    :close-on-overlay="props.closeOnOverlay"
    :show-close-button="props.showCloseButton"
    :show-grabber="props.showGrabber"
    class="product-selection-modal"
    @hide="onHide"
  >
    <template #body="{ close }">
      <div class="product-selection-content d-flex flex-column gap-3">
        <!-- Alert Infotips Banner (Reused from AlertVarian.vue) -->
        <div v-if="props.alertMessage" class="product-alert-wrapper">
          <AlertVarian
            color="info"
            variant="aksen"
            :label="props.alertMessage"
            :hide-action="true"
          />
        </div>

        <!-- Product Option Cards List -->
        <div class="product-options-list d-flex flex-column gap-3" role="radiogroup" :aria-label="props.title">
          <button
            v-for="product in productList"
            :key="product.id"
            type="button"
            role="radio"
            :aria-checked="selectedId === product.id"
            class="product-option-card w-100 text-start"
            :class="{ 'is-selected': selectedId === product.id, 'is-disabled': product.disabled }"
            :disabled="product.disabled"
            @click="selectProduct(product)"
          >
            <!-- Content Left: Title and Subtitle -->
            <div class="product-card-text">
              <div class="product-card-title">{{ product.title }}</div>
              <div class="product-card-desc">{{ product.description }}</div>
            </div>

            <!-- Content Right: Illustrative Icon Badge -->
            <div class="product-card-icon-wrap" aria-hidden="true">
              <!-- Preset 1: Pegadaian Kresna (Payroll Loan) -->
              <template v-if="product.type === 'kresna' || (!product.icon && product.id === 'kresna')">
                <svg width="48" height="48" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M24 48C37.2548 48 48 37.2548 48 24C48 10.7452 37.2548 0 24 0C10.7452 0 0 10.7452 0 24C0 37.2548 10.7452 48 24 48Z" fill="#E6F6F3"/>
                  <path d="M14.6343 21.865V35.7593C14.6343 37.2165 15.7228 38.3907 17.0686 38.3907H32.12C33.4657 38.3907 34.88 37.2079 34.88 35.7593V15.2479C34.88 13.7907 33.7914 12.6165 32.4457 12.6165H22.9228L14.6428 21.8736L14.6343 21.865Z" fill="#5297D1"/>
                  <path d="M32.12 38.7165H17.0686C15.5515 38.7165 14.3086 37.3879 14.3086 35.7593V21.7451L22.7686 12.2908H32.4372C33.9543 12.2908 35.1972 13.6193 35.1972 15.2479V35.7593C35.1972 37.4479 33.5686 38.7165 32.12 38.7165ZM14.96 21.9936V35.7593C14.96 37.0365 15.9115 38.0736 17.0772 38.0736H32.1286C33.2514 38.0736 34.5629 37.0622 34.5629 35.7593V15.2479C34.5629 13.9708 33.6115 12.9336 32.4457 12.9336H23.0686L14.9686 21.9936H14.96Z" fill="#252528"/>
                  <path d="M12.7056 19.9365V33.8308C12.7056 35.2879 13.7941 36.4622 15.1399 36.4622H30.5084C31.8541 36.4622 32.9427 35.2793 32.9427 33.8308V13.3108C32.9427 11.8536 31.8541 10.6793 30.5084 10.6793H20.9856L12.7056 19.9365Z" fill="#E8F1F9"/>
                  <path d="M20.8911 10.7737V17.5965C20.8911 18.8308 19.9654 19.8337 18.8254 19.8337L12.7568 20.0308L20.8911 10.7737Z" fill="#5297D1"/>
                  <path d="M30.5085 36.7794H15.1399C13.6227 36.7794 12.3799 35.4508 12.3799 33.8222V19.8079L20.8399 10.3536H30.5085C32.0256 10.3536 33.2685 11.6822 33.2685 13.3108V33.8222C33.2685 35.4508 32.0342 36.7794 30.5085 36.7794ZM13.0227 20.0565V33.8222C13.0227 35.0994 13.9742 36.1365 15.1399 36.1365H30.5085C31.6742 36.1365 32.6256 35.0994 32.6256 33.8222V13.3108C32.6256 12.0336 31.6742 10.9965 30.5085 10.9965H21.1313L13.0313 20.0565H13.0227Z" fill="#252528"/>
                  <path d="M12.7569 20.3564C12.6369 20.3564 12.5169 20.2879 12.4655 20.1679C12.414 20.0479 12.4312 19.9107 12.5169 19.8164L20.6512 10.5593C20.7369 10.4564 20.8826 10.4222 21.0026 10.4736C21.1312 10.525 21.2083 10.645 21.2083 10.7736V17.5964C21.2083 19.0107 20.1369 20.1507 18.8169 20.1507L12.7569 20.3479C12.7569 20.3479 12.7569 20.3479 12.7483 20.3479L12.7569 20.3564ZM20.574 11.6307L13.494 19.6879L18.8255 19.5164C19.794 19.5164 20.5826 18.6593 20.5826 17.605V11.6393L20.574 11.6307Z" fill="#252528"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.6856 27.3933C24.4173 27.3933 25.8277 25.9643 25.8277 24.1965C25.8277 22.4286 24.4266 20.9996 22.6856 20.9996C20.9445 20.9996 19.5435 22.4286 19.5435 24.1965C19.5435 25.9643 20.9445 27.3933 22.6856 27.3933Z" fill="#00883E"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.1732 27.3933C23.6849 27.3933 24.9124 25.9643 24.9124 24.1965C24.9124 22.4286 23.6849 20.9996 22.1732 20.9996C20.6616 20.9996 19.4341 22.4286 19.4341 24.1965C19.4341 25.9643 20.6616 27.3933 22.1732 27.3933Z" fill="#00AB4E"/>
                  <path d="M22.686 20.7428C24.5733 20.7431 26.0845 22.2916 26.0845 24.1969C26.0842 26.1025 24.5633 27.6498 22.686 27.65C20.7987 27.65 19.2868 26.1022 19.2866 24.1969C19.2866 22.2914 20.7986 20.7428 22.686 20.7428Z" stroke="#252528" stroke-width="0.514286"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M23.2634 28.9135C20.424 28.9135 17.9877 30.1864 16.9792 31.8261C16.5121 32.5866 17.0618 33.5754 17.9597 33.6394C18.9764 33.7128 20.6348 33.7768 23.254 33.7768C25.8732 33.7768 27.5316 33.7128 28.5483 33.6394C29.4462 33.5754 30.0052 32.5948 29.5289 31.8261C28.5215 30.1864 26.0852 28.9135 23.2447 28.9135H23.2634Z" fill="#00883E"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.1397 28.7596C19.4134 28.7596 17.0789 30.0698 16.1103 31.7643C15.6576 32.5516 16.1905 33.5683 17.0518 33.6335C18.0283 33.7069 19.6268 33.7803 22.1397 33.7803C24.6526 33.7803 26.2511 33.7069 27.2276 33.6335C28.0979 33.5695 28.6217 32.5528 28.1691 31.7643C27.2016 30.0698 24.8659 28.7596 22.1397 28.7596Z" fill="#00AB4E"/>
                  <path d="M22.6929 28.6566V28.6576C25.5884 28.6631 28.1118 29.9594 29.1763 31.6908H29.1772C29.7661 32.6412 29.0663 33.8194 27.9966 33.8959C26.9716 33.9698 25.3066 34.0336 22.6841 34.0336C20.0614 34.0336 18.3956 33.9698 17.3706 33.8959C16.2975 33.8189 15.6134 32.6307 16.1899 31.6918L16.2944 31.5297C17.4138 29.8795 19.8702 28.663 22.6743 28.6576V28.6566H22.6929Z" stroke="#252528" stroke-width="0.514286"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M23.4553 31.428L22.8881 32.4099C22.7681 32.6173 22.4699 32.6173 22.3499 32.4099L21.7827 31.428C21.7442 31.3605 21.7314 31.2813 21.7489 31.2055L22.1845 29.2464C22.216 29.1043 22.3418 29.0029 22.4874 29.0029H22.7506C22.8962 29.0029 23.022 29.1043 23.0535 29.2464L23.4891 31.2055C23.5066 31.2813 23.4937 31.3616 23.4553 31.428Z" fill="#CC9D3F"/>
                  <path d="M23.0104 31.4289C23.0488 31.3613 23.0616 31.2821 23.0441 31.2064L22.6085 29.2472C22.584 29.1354 22.5002 29.0504 22.3965 29.0189C22.2917 29.0515 22.209 29.1366 22.1845 29.2472L21.7489 31.2064C21.7314 31.2821 21.7442 31.3625 21.7827 31.4289L22.3499 32.4108C22.3627 32.4341 22.379 32.4539 22.3965 32.4714C22.414 32.4539 22.4291 32.4329 22.4431 32.4108L23.0104 31.4289Z" fill="#FFC54F"/>
                  <path d="M22.751 28.7461C23.0173 28.7463 23.2472 28.9312 23.3047 29.1904L23.7402 31.1494H23.7393C23.7712 31.2894 23.7479 31.4355 23.6777 31.5566L23.1104 32.5381V32.5391C22.8912 32.9171 22.3459 32.9173 22.127 32.5391V32.5381L21.5596 31.5566V31.5557C21.4907 31.4346 21.4654 31.2889 21.498 31.1475L21.9336 29.1904C21.9912 28.9312 22.2209 28.7461 22.4873 28.7461H22.751Z" stroke="#252528" stroke-width="0.514286"/>
                </svg>
              </template>

              <!-- Preset 2: Arrum Multiguna Internal (Syariah Loan) -->
              <template v-else-if="product.type === 'arrum' || (!product.icon && product.id === 'arrum')">
                <svg width="48" height="48" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M24 48C37.2548 48 48 37.2548 48 24C48 10.7452 37.2548 0 24 0C10.7452 0 0 10.7452 0 24C0 37.2548 10.7452 48 24 48Z" fill="#E6EDEC"/>
                  <path d="M14.6343 21.865V35.7593C14.6343 37.2165 15.7228 38.3907 17.0686 38.3907H32.12C33.4657 38.3907 34.88 37.2079 34.88 35.7593V15.2479C34.88 13.7907 33.7914 12.6165 32.4457 12.6165H22.9228L14.6428 21.8736L14.6343 21.865Z" fill="#407972"/>
                  <path d="M32.12 38.7165H17.0686C15.5515 38.7165 14.3086 37.3879 14.3086 35.7593V21.7451L22.7686 12.2908H32.4372C33.9543 12.2908 35.1972 13.6193 35.1972 15.2479V35.7593C35.1972 37.4479 33.5686 38.7165 32.12 38.7165ZM14.96 21.9936V35.7593C14.96 37.0365 15.9115 38.0736 17.0772 38.0736H32.1286C33.2514 38.0736 34.5629 37.0622 34.5629 35.7593V15.2479C34.5629 13.9708 33.6115 12.9336 32.4457 12.9336H23.0686L14.9686 21.9936H14.96Z" fill="#252528"/>
                  <path d="M12.7056 19.9365V33.8308C12.7056 35.2879 13.7941 36.4622 15.1399 36.4622H30.5084C31.8541 36.4622 32.9427 35.2793 32.9427 33.8308V13.3108C32.9427 11.8536 31.8541 10.6793 30.5084 10.6793H20.9856L12.7056 19.9365Z" fill="#E8F1F9"/>
                  <path d="M20.8911 10.7737V17.5965C20.8911 18.8308 19.9654 19.8337 18.8254 19.8337L12.7568 20.0308L20.8911 10.7737Z" fill="#407972"/>
                  <path d="M30.5085 36.7794H15.1399C13.6227 36.7794 12.3799 35.4508 12.3799 33.8222V19.8079L20.8399 10.3536H30.5085C32.0256 10.3536 33.2685 11.6822 33.2685 13.3108V33.8222C33.2685 35.4508 32.0342 36.7794 30.5085 36.7794ZM13.0227 20.0565V33.8222C13.0227 35.0994 13.9742 36.1365 15.1399 36.1365H30.5085C31.6742 36.1365 32.6256 35.0994 32.6256 33.8222V13.3108C32.6256 12.0336 31.6742 10.9965 30.5085 10.9965H21.1313L13.0313 20.0565H13.0227Z" fill="#252528"/>
                  <path d="M12.7569 20.3564C12.6369 20.3564 12.5169 20.2879 12.4655 20.1679C12.414 20.0479 12.4312 19.9107 12.5169 19.8164L20.6512 10.5593C20.7369 10.4564 20.8826 10.4222 21.0026 10.4736C21.1312 10.525 21.2083 10.645 21.2083 10.7736V17.5964C21.2083 19.0107 20.1369 20.1507 18.8169 20.1507L12.7569 20.3479C12.7569 20.3479 12.7569 20.3479 12.7483 20.3479L12.7569 20.3564ZM20.574 11.6307L13.494 19.6879L18.8255 19.5164C19.794 19.5164 20.5826 18.6593 20.5826 17.605V11.6393L20.574 11.6307Z" fill="#252528"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.6856 27.3933C24.4173 27.3933 25.8277 25.9643 25.8277 24.1965C25.8277 22.4286 24.4266 20.9996 22.6856 20.9996C20.9445 20.9996 19.5435 22.4286 19.5435 24.1965C19.5435 25.9643 20.9445 27.3933 22.6856 27.3933Z" fill="#00883E"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.1732 27.3933C23.6849 27.3933 24.9124 25.9643 24.9124 24.1965C24.9124 22.4286 23.6849 20.9996 22.1732 20.9996C20.6616 20.9996 19.4341 22.4286 19.4341 24.1965C19.4341 25.9643 20.6616 27.3933 22.1732 27.3933Z" fill="#00AB4E"/>
                  <path d="M22.686 20.7428C24.5733 20.7431 26.0845 22.2916 26.0845 24.1969C26.0842 26.1025 24.5633 27.6498 22.686 27.65C20.7987 27.65 19.2868 26.1022 19.2866 24.1969C19.2866 22.2914 20.7986 20.7428 22.686 20.7428Z" stroke="#252528" stroke-width="0.514286"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M23.2634 28.9135C20.424 28.9135 17.9877 30.1864 16.9792 31.8261C16.5121 32.5866 17.0618 33.5754 17.9597 33.6394C18.9764 33.7128 20.6348 33.7768 23.254 33.7768C25.8732 33.7768 27.5316 33.7128 28.5483 33.6394C29.4462 33.5754 30.0052 32.5948 29.5289 31.8261C28.5215 30.1864 26.0852 28.9135 23.2447 28.9135H23.2634Z" fill="#00883E"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M22.1397 28.7596C19.4134 28.7596 17.0789 30.0698 16.1103 31.7643C15.6576 32.5516 16.1905 33.5683 17.0518 33.6335C18.0283 33.7069 19.6268 33.7803 22.1397 33.7803C24.6526 33.7803 26.2511 33.7069 27.2276 33.6335C28.0979 33.5695 28.6217 32.5528 28.1691 31.7643C27.2016 30.0698 24.8659 28.7596 22.1397 28.7596Z" fill="#00AB4E"/>
                  <path d="M22.6929 28.6566V28.6576C25.5884 28.6631 28.1118 29.9594 29.1763 31.6908H29.1772C29.7661 32.6412 29.0663 33.8194 27.9966 33.8959C26.9716 33.9698 25.3066 34.0336 22.6841 34.0336C20.0614 34.0336 18.3956 33.9698 17.3706 33.8959C16.2975 33.8189 15.6134 32.6307 16.1899 31.6918L16.2944 31.5297C17.4138 29.8795 19.8702 28.663 22.6743 28.6576V28.6566H22.6929Z" stroke="#252528" stroke-width="0.514286"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M23.4553 31.428L22.8881 32.4099C22.7681 32.6173 22.4699 32.6173 22.3499 32.4099L21.7827 31.428C21.7442 31.3605 21.7314 31.2813 21.7489 31.2055L22.1845 29.2464C22.216 29.1043 22.3418 29.0029 22.4874 29.0029H22.7506C22.8962 29.0029 23.022 29.1043 23.0535 29.2464L23.4891 31.2055C23.5066 31.2813 23.4937 31.3616 23.4553 31.428Z" fill="#CC9D3F"/>
                  <path d="M23.0104 31.4289C23.0488 31.3613 23.0616 31.2821 23.0441 31.2064L22.6085 29.2472C22.584 29.1354 22.5002 29.0504 22.3965 29.0189C22.2917 29.0515 22.209 29.1366 22.1845 29.2472L21.7489 31.2064C21.7314 31.2821 21.7442 31.3625 21.7827 31.4289L22.3499 32.4108C22.3627 32.4341 22.379 32.4539 22.3965 32.4714C22.414 32.4539 22.4291 32.4329 22.4431 32.4108L23.0104 31.4289Z" fill="#FFC54F"/>
                  <path d="M22.751 28.7461C23.0173 28.7463 23.2472 28.9312 23.3047 29.1904L23.7402 31.1494H23.7393C23.7712 31.2894 23.7479 31.4355 23.6777 31.5566L23.1104 32.5381V32.5391C22.8912 32.9171 22.3459 32.9173 22.127 32.5391V32.5381L21.5596 31.5566V31.5557C21.4907 31.4346 21.4654 31.2889 21.498 31.1475L21.9336 29.1904C21.9912 28.9312 22.2209 28.7461 22.4873 28.7461H22.751Z" stroke="#252528" stroke-width="0.514286"/>
                  <path d="M29.2628 40.8285C28.1419 40.1691 27.2994 39.0922 26.9478 37.8174C26.8306 37.3852 26.7646 36.931 26.7646 36.4622C26.7646 33.6636 29.0284 31.3999 31.8269 31.3999C34.6255 31.3999 36.8892 33.6636 36.8892 36.4622C36.8892 39.2607 34.6255 41.5244 31.8269 41.5244C30.8892 41.5244 30.0174 41.268 29.2628 40.8285Z" fill="#E07E26"/>
                  <path d="M31.8265 41.8542C30.8668 41.8542 29.9218 41.5978 29.0939 41.1142C27.8778 40.4036 27.006 39.2608 26.625 37.9055C26.4932 37.4439 26.4272 36.9604 26.4272 36.4622C26.4272 33.4879 28.8448 31.0703 31.8192 31.0703C34.7935 31.0703 37.2111 33.4879 37.2111 36.4622C37.2111 39.4366 34.7935 41.8542 31.8192 41.8542H31.8265ZM31.8265 31.7223C29.2111 31.7223 27.0866 33.8469 27.0866 36.4622C27.0866 36.8945 27.1452 37.3194 27.2551 37.7296C27.5848 38.9238 28.354 39.9275 29.4236 40.5502C30.1489 40.9751 30.9767 41.2022 31.8192 41.2022C34.4346 41.2022 36.5591 39.0776 36.5591 36.4622C36.5591 33.8469 34.4346 31.7223 31.8192 31.7223H31.8265Z" fill="white"/>
                  <path d="M31.8271 42.4622C28.5158 42.4622 25.8271 39.7735 25.8271 36.4622C25.8271 33.1508 28.5158 30.4622 31.8271 30.4622C35.1385 30.4622 37.8271 33.1508 37.8271 36.4622C37.8271 39.7735 35.1385 42.4622 31.8271 42.4622ZM31.8271 31.0922C28.8674 31.0922 26.4572 33.5025 26.4572 36.4622C26.4572 39.4219 28.8674 41.8321 31.8271 41.8321C34.7869 41.8321 37.1971 39.4219 37.1971 36.4622C37.1971 33.5025 34.7869 31.0922 31.8271 31.0922Z" fill="#252528"/>
                  <path d="M33.2903 34.6116C33.3659 34.3789 33.6951 34.3789 33.7707 34.6116L34.0409 35.443C34.0747 35.547 34.1716 35.6175 34.2811 35.6175H35.1552C35.3999 35.6175 35.5016 35.9306 35.3037 36.0744L34.5965 36.5882C34.508 36.6525 34.4709 36.7665 34.5047 36.8706L34.7749 37.702C34.8505 37.9347 34.5841 38.1282 34.3862 37.9844L33.679 37.4705C33.5905 37.4062 33.4706 37.4062 33.3821 37.4705L32.6748 37.9844C32.4769 38.1282 32.2106 37.9347 32.2862 37.702L32.5563 36.8706C32.5901 36.7665 32.5531 36.6525 32.4646 36.5882L31.7574 36.0744C31.5594 35.9306 31.6611 35.6175 31.9058 35.6175H32.78C32.8894 35.6175 32.9864 35.547 33.0202 35.443L33.2903 34.6116Z" fill="white"/>
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M33.352 39.9533C33.4605 39.9178 33.4201 39.7568 33.306 39.7529C31.8397 39.7022 30.4698 38.6973 29.9639 37.1529C29.4581 35.6085 29.9679 33.9878 31.1202 33.0795C31.2096 33.009 31.1471 32.8557 31.0388 32.8911C29.0669 33.5371 27.9861 35.6416 28.6249 37.5918C29.2636 39.5419 31.3801 40.5992 33.352 39.9533Z" fill="white"/>
                </svg>
              </template>

              <!-- Custom Slot Icon -->
              <template v-else>
                <span v-if="product.icon" v-html="product.icon"></span>
                <span v-else class="text-secondary fw-bold">#</span>
              </template>
            </div>
          </button>
          <!-- Actions Button Group (Bisa dikustomisasi via slot #actions) -->
          <slot
            name="actions"
            :close="close"
            :selected="selectedId"
            :submit="() => handleSubmit(close)"
            :cancel="() => handleCancel(close)"
          >
            <div class="d-flex flex-column gap-2 w-100">
              <!-- Action Kembali (Reused Button type="neutral" / outline) -->
              <Button
                type="neutral"
                size="lg"
                :label="props.cancelText"
                class="w-100"
                @click="handleCancel(close)"
              />

              <!-- Action Lanjutkan Pengajuan (Reused Button type="primary") -->
              <Button
                type="primary"
                size="lg"
                :label="props.confirmText"
                :disabled="!selectedId"
                class="w-100"
                @click="handleSubmit(close)"
              />
            </div>
          </slot>
        </div>
      </div>
    </template>

    <!-- Slot Footer Terpisah (Opsional, aktif jika template #footer disediakan consumer) -->
    <template #footer="{ close }" v-if="$slots.footer">
      <slot
        name="footer"
        :close="close"
        :selected="selectedId"
        :submit="() => handleSubmit(close)"
        :cancel="() => handleCancel(close)"
      />
    </template>
  </ModalBottomSheet>
</template>

<script setup>
/**
 * @file ProductSelectionModal.vue
 * @description Komponen khusus dialog pemilihan produk pengajuan kredit/pinjaman Pegadaian
 * yang diadaptasi secara presisi 1:1 dari desain Figma (Node 2415:24648).
 * Mengintegrasikan ModalBottomSheet adaptif (Desktop Modal ↔ Mobile BottomSheet),
 * AlertVarian aksen biru, Button Pegadaian (Button.vue), dan kartu seleksi opsi produk pinjaman Kresna & Arrum Syariah.
 * 
 * @prop {boolean} modelValue - Visibilitas dialog (v-model)
 * @prop {string} [selected] - ID produk yang terpilih (v-model:selected)
 * @prop {string} [title='Pilih Produk Pengajuan'] - Judul dialog modal
 * @prop {string} [alertMessage] - Teks pesan tips panduan
 * @prop {Array} [products] - Daftar produk pilihan kustom
 * @prop {string} [cancelText='Kembali'] - Label tombol kembali
 * @prop {string} [confirmText='Lanjutkan Pengajuan'] - Label tombol konfirmasi
 * @prop {'auto' | 'modal' | 'bottom-sheet'} [mode='auto'] - Mode tampilan dialog
 * @prop {boolean} [persistent=false] - Mencegah dialog ditutup via backdrop / ESC
 * @prop {boolean} [closeOnOverlay=true] - Menutup modal saat area overlay/backdrop luar diklik
 * @prop {boolean} [showCloseButton=false] - Menampilkan tombol silang tutup
 * @prop {boolean} [showGrabber=true] - Menampilkan grabber pill bar saat di mobile bottom-sheet
 * 
 * @slot header - Kustomisasi seluruh area bar header modal/bottom sheet (scoped { close })
 * @slot alert - Kustomisasi area banner tips panduan di atas opsi produk
 * @slot actions - Kustomisasi tombol aksi Kembali & Lanjutkan di dalam body (scoped { close, selected, submit, cancel })
 * @slot footer - Bar footer terpisah di luar area body jika diperlukan (scoped { close, selected, submit, cancel })
 * @slot body - Kustomisasi seluruh konten isi dialog modal (scoped { close })
 * 
 * @emits update:modelValue - Mengubah state visibilitas dialog
 * @emits update:selected - Mengubah ID produk terpilih
 * @emits submit - Dipancarkan saat tombol konfirmasi diklik dengan payload objek produk terpilih
 * @emits cancel - Dipancarkan saat tombol kembali atau overlay backdrop diklik
 * @emits change - Dipancarkan saat pilihan kartu opsi produk berganti
 * @emits hide - Dipancarkan saat dialog modal mulai menutup
 */
import { ref, watch, computed } from 'vue'
import ModalBottomSheet from './ModalBottomSheet.vue'
import AlertVarian from '@/components/Alert/AlertVarian.vue'
import Button from '@/components/Button/Button.vue'

defineOptions({
  name: 'ProductSelectionModal'
})

const props = defineProps({
  title: {
    type: String,
    default: 'Pilih Produk Pengajuan'
  },
  alertMessage: {
    type: String,
    default: 'Kedua produk merupakan pinjaman karyawan. Pilih salah satu berdasarkan preferensi Anda.'
  },
  products: {
    type: Array,
    default: () => [
      {
        id: 'kresna',
        type: 'kresna',
        title: 'Pegadaian Kresna',
        description: 'Fasilitas pinjaman bagi karyawan dengan jaminan payroll.'
      },
      {
        id: 'arrum',
        type: 'arrum',
        title: 'Arrum Multiguna Internal',
        description: 'Fasilitas pinjaman bagi karyawan dengan jaminan SK Karyawan berdasarkan prinsip syariah.'
      }
    ]
  },
  selected: {
    type: String,
    default: ''
  },
  cancelText: {
    type: String,
    default: 'Kembali'
  },
  confirmText: {
    type: String,
    default: 'Lanjutkan Pengajuan'
  },
  size: {
    type: String,
    default: 'sm'
  },
  mode: {
    type: String,
    default: 'auto'
  },
  persistent: {
    type: Boolean,
    default: false
  },
  closeOnOverlay: {
    type: Boolean,
    default: true
  },
  showCloseButton: {
    type: Boolean,
    default: false
  },
  showGrabber: {
    type: Boolean,
    default: true
  }
})

const emit = defineEmits(['update:modelValue', 'update:selected', 'submit', 'cancel', 'change', 'hide'])

const isOpen = defineModel({ default: false })
const selectedId = ref(props.selected || '')

watch(
  () => props.selected,
  (newVal) => {
    selectedId.value = newVal || ''
  }
)

const productList = computed(() => props.products)

const selectProduct = (product) => {
  if (product.disabled) return
  selectedId.value = product.id
  emit('update:selected', product.id)
  emit('change', product)
}

const handleCancel = (close) => {
  emit('cancel')
  if (typeof close === 'function') close()
  else isOpen.value = false
}

const handleSubmit = (close) => {
  const chosen = productList.value.find((p) => p.id === selectedId.value)
  emit('submit', chosen || { id: selectedId.value })
  if (typeof close === 'function') close()
  else isOpen.value = false
}

const onHide = (event) => {
  emit('hide', event)
  if (event?.trigger === 'backdrop') {
    emit('cancel')
  }
}
</script>

<style lang="scss" scoped>
.product-selection-modal {
  /* Override default padding to achieve exact Figma 16px rhythm */
  :deep(.modal-bs-body) {
    padding: 16px;
  }
  :deep(.modal-bs-footer) {
    padding: 16px;
    border-top: none;
  }
}

.product-alert-wrapper,
.modal {
  :deep(.alert) {
    margin-bottom: 0;
    border-radius: 6px;
    padding: 12px;
    font-size: var(--g-kit-font-size-omicron, 16px);
    line-height: var(--g-kit-line-height-omicron, 24px);
    font-weight: var(--g-kit-font-weight-normal, 600);
    color: var(--g-kit-black-80, #252528);
  }
}

/* Option Card Trigger Button Styling */
.product-option-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 16px;
  border-radius: 12px;
  background-color: var(--g-kit-white, #ffffff);
  border: 1px solid var(--g-kit-black-20, #eeeeef);
  box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.08), 0px 0px 2px 0px rgba(0, 0, 0, 0.04);
  cursor: pointer;
  text-align: left;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  user-select: none;
  gap: 12px;
  font-family: inherit;

  &:hover:not(.is-disabled) {
    box-shadow: 0px 4px 12px 0px rgba(0, 0, 0, 0.12), 0px 0px 3px 0px rgba(0, 0, 0, 0.06);
    border-color: var(--g-kit-lime-50, #00ab4e);
  }

  /* Active / Selected trigger state: --g-kit-lime-10 background + --g-kit-lime-50 border */
  &.is-selected {
    background-color: var(--g-kit-lime-10, #e6f6ea);
    border-color: var(--g-kit-lime-10, #e6f6ea);
    box-shadow: 0px 2px 6px 0px rgba(0, 0, 0, 0.14), 0px 0px 2px 0px rgba(0, 0, 0, 0.08);
  }

  &.is-disabled {
    opacity: 0.5;
    cursor: not-allowed;
    pointer-events: none;
  }

  &:focus-visible {
    outline: 2px solid var(--g-kit-lime-50, #00ab4e);
    outline-offset: 2px;
  }
}

.product-card-text {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;

  .product-card-title {
    font-size: var(--g-kit-font-size-omicron, 16px);
    line-height: var(--g-kit-line-height-omicron, 24px);
    font-weight: var(--g-kit-font-weight-bold, 800);
    color: var(--g-kit-black-80, #252528);
  }

  .product-card-desc {
    font-size: var(--g-kit-font-size-sigma, 14px);
    line-height: var(--g-kit-line-height-sigma, 20px);
    font-weight: var(--g-kit-font-weight-normal, 600);
    color: var(--g-kit-black-60, #58585b);
  }
}

.product-card-icon-wrap {
  position: relative;
  width: 48px;
  height: 48px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;

  svg {
    display: block;
    width: 48px;
    height: 48px;
  }
}
</style>
