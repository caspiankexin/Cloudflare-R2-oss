<script setup>
import { computed } from "vue";

const props = defineProps({
  contentType: {
    type: String,
    default: "",
  },
  name: {
    type: String,
    default: "",
  },
  thumbnail: {
    type: String,
    default: "",
  },
  size: {
    type: Number,
    default: 48,
  },
  kind: {
    type: String,
    default: "file",
  },
});

const EXT_TYPES = {
  pdf: "pdf",
  zip: "zip", rar: "zip", "7z": "zip", gz: "zip", tar: "zip", bz2: "zip",
  png: "image", jpg: "image", jpeg: "image", gif: "image", webp: "image",
  svg: "image", bmp: "image", ico: "image", heic: "image", avif: "image",
  mp4: "video", mov: "video", avi: "video", mkv: "video", webm: "video", m4v: "video",
  mp3: "audio", wav: "audio", flac: "audio", ogg: "audio", m4a: "audio", aac: "audio",
  html: "code", htm: "code", xml: "code", js: "code", mjs: "code", css: "code",
  json: "code", ts: "code", vue: "code", py: "code", sh: "code", yml: "code", yaml: "code",
  txt: "text", md: "text", log: "text", doc: "text", docx: "text",
  xls: "text", xlsx: "text", ppt: "text", pptx: "text", csv: "text", rtf: "text",
};

const ICON_PATHS = {
  folder:
    "M10 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V8c0-1.1-.9-2-2-2h-8l-2-2z",
  image:
    "M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z",
  video:
    "M17 10.5V7c0-.55-.45-1-1-1H4c-.55 0-1 .45-1 1v10c0 .55.45 1 1 1h12c.55 0 1-.45 1-1v-3.5l4 4v-11l-4 4z",
  audio:
    "M12 3v9.28a4.39 4.39 0 0 0-1.5-.28C8.01 12 6 14.01 6 16.5S8.01 21 10.5 21c2.31 0 4.2-1.75 4.45-4H15V6h4V3h-7z",
  pdf:
    "M20 2H8c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm-8.5 7.5c0 .83-.67 1.5-1.5 1.5H9v2H7.5V7H10c.83 0 1.5.67 1.5 1.5v1zm5 2c0 .83-.67 1.5-1.5 1.5h-2.5V7H15c.83 0 1.5.67 1.5 1.5v3zm-3-3h1v2h-1v-2zm-3.5 0h1v1h-1v-1zM3 6H1v13c0 1.1.9 2 2 2h13v-2H3V6z",
  zip:
    "M20.54 5.23l-1.39-1.68C18.88 3.21 18.47 3 18 3H6c-.47 0-.88.21-1.16.55L3.46 5.23C3.17 5.57 3 6.02 3 6.5V19c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V6.5c0-.48-.17-.93-.46-1.27zM12 17.5L6.5 12H10v-2h4v2h3.5L12 17.5zM5.12 5l.81-1h12l.94 1H5.12z",
  code:
    "M9.4 16.6 4.8 12l4.6-4.6L8 6l-6 6 6 6 1.4-1.4zm5.2 0 4.6-4.6-4.6-4.6L16 6l6 6-6 6-1.4-1.4z",
  text:
    "M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z",
  file:
    "M6 2c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6H6zm7 7V3.5L18.5 9H13z",
};

function extName() {
  const lower = props.name.toLowerCase();
  const dot = lower.lastIndexOf(".");
  return dot >= 0 ? lower.slice(dot + 1) : "";
}

const type = computed(() => {
  if (props.kind === "folder") return "folder";
  const ct = props.contentType || "";
  if (ct === "application/pdf") return "pdf";
  if (ct.startsWith("image/")) return "image";
  if (ct.startsWith("video/")) return "video";
  if (ct.startsWith("audio/")) return "audio";
  if (
    [
      "application/zip",
      "application/x-zip-compressed",
      "application/gzip",
      "application/vnd.rar",
      "application/x-7z-compressed",
      "application/x-tar",
    ].includes(ct)
  )
    return "zip";
  if (
    ct === "text/html" ||
    ct.startsWith("application/json") ||
    ct.startsWith("application/javascript") ||
    ct.startsWith("text/javascript")
  ) {
    return EXT_TYPES[extName()] === "code" ? "code" : ct === "text/html" ? "code" : "text";
  }
  const byExt = EXT_TYPES[extName()];
  if (byExt) return byExt;
  if (ct.startsWith("text/")) return "text";
  return "file";
});

const path = computed(() => ICON_PATHS[type.value] || ICON_PATHS.file);
const glyphSize = computed(() => Math.round(props.size * 0.55));
</script>

<template>
  <div
    class="mime-badge"
    :class="'t-' + type"
    :style="{ width: size + 'px', height: size + 'px' }"
  >
    <img
      v-if="thumbnail"
      :src="thumbnail"
      :width="size"
      :height="size"
      alt=""
      loading="lazy"
      style="width: 100%; height: 100%; object-fit: cover"
    />
    <svg
      v-else
      xmlns="http://www.w3.org/2000/svg"
      viewBox="0 0 24 24"
      :width="glyphSize"
      :height="glyphSize"
      fill="currentColor"
      aria-hidden="true"
    >
      <path :d="path" />
    </svg>
  </div>
</template>
