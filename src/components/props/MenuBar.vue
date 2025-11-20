<script setup>
// 8번 문제: 메뉴 배열과 현재 활성화된 뷰를 props로 받습니다.
defineProps({
    menus: {
        type: Array,
        required: true
    },
    currentView: String
});

// 8번 문제: 뷰 변경 이벤트를 상위로 emit
const emit = defineEmits(['change-view']);

const selectView = (key) => {
    emit('change-view', key);
};
</script>

<template>
    <div class="menu">
        <button 
            v-for="menu in menus" 
            :key="menu.key" 
            :class="{ active: currentView === menu.key }" 
            @click="selectView(menu.key)"
        >
            {{ menu.label }}
        </button>
    </div>
</template>

<style scoped>
.menu {
    margin: 0.4rem 0;
}
button {
    margin: 0.5rem;
    padding: 0.5rem;
    cursor: pointer;
    border: 1px solid #ccc;
    background-color: #f0f0f0;
    border-radius: 5px;
}
.active {
    background-color: steelblue;
    color: aliceblue;
    border: 2px solid steelblue;
}
</style>