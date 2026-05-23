<script setup lang="ts">
import { ref } from 'vue'

    const preview = ref<string | null>(null)

    function dragover(file: any) {
        console.log("Presented: " + file)
    }

    function drop(file: any) {
        const filePreview = file.dataTransfer.files[0]
        preview.value = URL.createObjectURL(filePreview)
    }
</script>

<template> 
    <div 
        @dragover="dragover"
        @drop="drop"
        class="flex flex-col border rounded-xl space-y-3 w-1/2 m-auto">
            <span v-if="!preview">
                Upload document
            </span>
            <div v-if="preview" class="m-auto p-5">
                <img :src="preview" alt="Nothing provided">
            </div>
            <div v-show="!preview">
                <input type="file">
            </div>
            
            <span v-if="!preview">
                MP4 or GIF (max. 10MB)
            </span>
        </div>
</template>