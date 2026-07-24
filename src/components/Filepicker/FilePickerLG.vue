<template>
  <div
    class="custom-file-upload"
    :class="{ fileName: fileName && !imageOnly, hns: !imageOnly }"
    @dragover.prevent="onDragOver"
    @dragleave="onDragLeave"
    @drop.prevent="onFileDrop"
  >
    <div
      class="custom-file-upload__box-input"
      :class="{ 'd-none': previewImage || (isLoading && loaderType === 'inline') }"
    >
      <span v-if="imageOnly" class="custom-file-upload__box-input-icon">
        <img src="../../assets/images/image-upload.svg" alt="" style="width: 80px; height: 80px;" />
      </span>
      <span v-else class="custom-file-upload__box-input-icon">
        <img src="../../assets/icon/upload.svg" alt="" />
        <p class="mb-0 ms-2">
          Tarik file ke sini atau <b class="text-green">pilih dari perangkat</b>
        </p>
      </span>

      <input
        type="file"
        id="gallery-photo-add"
        class="custom-file-upload__box-input-file"
        @change="handleFileChange"
        ref="file"
        :accept="
          csvOnly
            ? '.csv'
            : imageOnly
              ? 'image/*'
              : '.pdf,.doc,.docx,.xlsx,.csv,image/*'
        "
        multiple
        required
      />
    </div>

    <div v-if="isLoading && loaderType === 'inline'" class="loader-dots custom-file-upload__loading py-4" style="min-height: 120px;">
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
    </div>

    <div
      v-if="imageOnly && previewImage && !isLoading"
      class="custom-file-upload__box-preview"
      id="box-preview-image"
      :class="{ 'd-block': previewImage }"
    >
      <img
        @click="remove"
        v-if="previewImage || fileName"
        class="close-img"
        :class="{ 'd-block remove-button btn-close': previewImage || fileName }"
        src="../../assets/icon/cross.svg"
      />
      <img class="drop-zoon__image" :src="previewImage" alt="Preview" style="cursor: pointer;" @click="isPreviewOpen = true" />
    </div>
    <div
      v-else-if="fileName && !imageOnly"
      class="custom-file-upload__file-name"
    >
      <div v-if="!showFileURL">
        <img
          @click="remove"
          v-if="previewImage || fileName"
          class="close-img"
          :class="{
            'd-block remove-button btn-close': previewImage || fileName,
          }"
          src="../../assets/icon/cross.svg"
        />
        <span>{{ fileName }}</span>
      </div>
      <div v-else class="d-flex align-items-center justify-content-between">
        <span>{{ fileName }}</span>
        <a @click="handleFileData" class="text-green show-preview"
          >Lihat file</a
        >
      </div>
    </div>
  </div>
  <div v-if="fileError" class="error-text">
    {{ fileError }}
  </div>
  <LoadAnimate v-model="isLoading" v-if="loaderType === 'modal'" />

  <ModalSlider v-model="isPreviewOpen" :images="[previewImage]" title="Preview Gambar" />
</template>

<script>
import LoadAnimate from "../Modal/Load.vue";
import ModalSlider from "../Modal/ModalSlider.vue";

export default {
  name: "FilePickerLG",
  components: {
    LoadAnimate,
    ModalSlider,
  },
  props: {
    file: {
      type: [File, Object],
    },
    imageOnly: {
      type: Boolean,
      default: true,
    },
    csvOnly: {
      type: Boolean,
      default: false,
    },
    errorText: {
      type: String,
      default: "File terlalu besar, maksimal 1 MB.",
    },
    uniqueKey: {
      type: String,
      default: () => Math.random().toString(36).substring(2, 9),
    },
    maxSize: {
      type: Number,
      default: 1024 * 1024,
    },
    loaderType: {
      type: String,
      default: "inline", // "inline" or "modal"
    },
  },
  data() {
    return {
      previewImage: null,
      fileName: null,
      fileError: null,
      showFileURL: false,
      urlFile: null,
      isLoading: false,
      isPreviewOpen: false,
    };
  },
  emits: ["fileDropped", "fileRemoved", "errorPermission", "showUrlData"],
  methods: {
    imagesPreview1(files) {
      if (files && files[0]) {
        this.fileError = null;
        const selectedFile = files[0];

        if (selectedFile.size > this.maxSize) {
          this.fileError = this.errorText;
          this.previewImage = null;
          this.fileName = null;
          return;
        }

        this.fileName = selectedFile.name;
        const fileType = selectedFile.type;

        if (this.imageOnly && fileType.startsWith("image/")) {
          this.isLoading = true;
          const reader = new FileReader();
          reader.onload = (e) => {
            setTimeout(() => {
              this.previewImage = e.target.result;
              this.isLoading = false;
              this.$emit("fileDropped", selectedFile, this.uniqueKey);
            }, 1000);
          };
          reader.readAsDataURL(selectedFile);
        } else {
          this.previewImage = null;
          this.$emit("fileDropped", selectedFile, this.uniqueKey);
        }
      }
    },
    handleFileChange(event) {
      this.previewImage = null;
      this.fileName = null;
      this.fileError = null;
      const files = event.target.files;
      this.imagesPreview1(files);
    },
    onFileDrop(event) {
      const files = event.dataTransfer.files;
      this.fileError = null;
      this.previewImage = null;
      this.fileName = null;
      this.imagesPreview1(files);
    },
    remove() {
      this.previewImage = null;
      this.fileName = null;
      this.fileError = null;
      this.$refs.file.value = null;
      this.$emit("fileRemoved", this.uniqueKey);
    },
    formatFileSize(sizeInBytes) {
      if (sizeInBytes < 1024) {
        return `${sizeInBytes} Bytes`;
      } else if (sizeInBytes < 1024 * 1024) {
        return `${(sizeInBytes / 1024).toFixed(2)} KB`;
      } else {
        return `${(sizeInBytes / (1024 * 1024)).toFixed(2)} MB`;
      }
    },
    handleFileData() {
      this.$emit("showUrlData", this.urlFile);
    },
    resetFileState() {
      this.previewImage = null;
      this.fileName = null;
      this.fileError = null;
      this.showFileURL = false;
      this.urlFile = null;
      this.isLoading = false;
    },
    setFilePreview(file) {
      this.urlFile = file;
      this.previewImage = file.type?.startsWith("image/")
        ? URL.createObjectURL(file)
        : null;
      this.fileName = `${file.name} - ${this.formatFileSize(file.size)}`;
      this.showFileURL = false;
    },
    async setUrlPreview(fileUrl) {
      try {
        this.isLoading = true;
        const response = await fetch(fileUrl);

        if (!response.ok) {
          throw new Error(response.statusText || "Failed to load file");
        }

        this.urlFile = fileUrl;
        const urlParts = fileUrl.split("/");
        const filename = urlParts[urlParts.length - 1].split("?")[0];
        const blob = await response.blob();

        this.previewImage = blob.type?.startsWith("image/")
          ? URL.createObjectURL(blob)
          : null;
        this.fileName = `${filename} - ${this.formatFileSize(blob.size)}`;
        this.showFileURL = true;
        this.isLoading = false;
      } catch (error) {
        console.error("Failed to fetch file:", error);
        this.resetFileState();
        this.fileError = "Failed to load file.";
        this.isLoading = false;
      }
    },
  },
  watch: {
    file: {
      async handler(newFile) {
        if (!newFile) {
          this.resetFileState();
        } else if (newFile instanceof File || newFile instanceof Blob) {
          this.fileError = null;
          this.setFilePreview(newFile);
        } else if (typeof newFile === "string") {
          this.fileError = null;
          await this.setUrlPreview(newFile);
        }
      },
      immediate: true,
    },
  },
};
</script>

<style lang="scss" scoped>
.hide {
  opacity: 0;
}

.custom-file-upload {
  &.drag-over {
    border-color: var(--g-kit-lime-50);
  }
}

.custom-file-upload__box-preview {
  z-index: 0;
  position: relative !important;
  width: auto !important;

  .close-img {
    position: absolute;
    top: 2px;
    right: 2px;
    cursor: pointer;
    width: 25px;
    height: 25px;
    background: center;
  }
}

.custom-file-upload__file-name {
  padding: 10px;
  color: #333;
  font-size: var(--g-kit-font-size-sigma);
  font-weight: var(--g-kit-font-weight-bold);
}

.remove-button {
  position: absolute;
  top: 4px;
  right: 4px;
  background-color: #ae1e22;
  color: white;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  font-weight: bold;
  opacity: 1;
  z-index: 999;
}

.show-preview {
  z-index: 999;
  cursor: pointer;
  font-weight: 800;
  font-size: 12px;
}

.fileName {
  background-color: var(--g-kit-lime-10);
  border: 1px solid var(--g-kit-lime-50);
  height: auto;
  min-height: unset;

  .remove-button {
    top: auto;
    padding: 0px;
    width: 20px;
    height: 20px;
    background: center;
  }

  .custom-file-upload__box-input {
    display: none;

    &.custom-file-upload__box-input-icon {
      align-items: center;
    }
  }

  .custom-file-upload__file-name {
    width: -webkit-fill-available;
  }
}

.hns {
  .text-green {
    color: var(--g-kit-lime-50);
  }
}

.error-text {
  color: red;
  font-size: 0.9em;
  margin-top: 5px;
}

.loader-dots {
  display: flex;
  align-items: center;
  justify-content: center;
}
.loader-dots .dot {
  height: 1rem;
  width: 1rem;
  border-radius: 1.5rem;
  margin-right: -4px;
  animation-name: bounce;
  animation-duration: 2.1s;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
}
.loader-dots .dot:nth-child(1) {
  background-color: var(--g-kit-kiwi-50);
  animation-delay: 0.3s;
}
.loader-dots .dot:nth-child(2) {
  background-color: var(--g-kit-lime-50);
  animation-delay: 0.6s;
}
.loader-dots .dot:nth-child(3) {
  background-color: var(--g-kit-broccoli-50);
  animation-delay: 0.9s;
}
@keyframes bounce {
  20% { transform: translateY(-0.6em); }
  40% { transform: translateY(0.4em); opacity: 0.7; }
  60% { transform: translateY(-0.2em); }
  80% { transform: translateY(-0.1em); }
  100% { transform: translateY(0em); }
}
</style>
