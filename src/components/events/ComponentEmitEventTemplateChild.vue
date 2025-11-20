<script setup>
// 입력값을 반응형으로 관리하기 위해 ref 사용
import { ref } from "vue";
// greet: input과 v-model로 양방향 바인딩되는 문자열 상태

const greet = ref("");

//-----------------------------------------------------------------------
//문제 1번 props로 "색상(color 추가하여 배경색 변경하기)"
//자식에서는 defineProps로 받으라고함. 
//DefineProps는 외부에서 어떤 정보를 받아들일지를 받는 함수. 
import{defineProps} from "vue";


//이 컴포넌트가 부모로 부터 color라는 데이터를 받을 준비를 함. 
//defin은 자동으로 전역에서 사용 가능하게 설정 되어있음 (Vue3)
//문제 4번도 부모에게 받는거라 'isActive'추가 함.
const props = defineProps(['color', 'isActive']);
//-----------------------------------------------------------------------

//문제 5번 추가: emit  (toggleEvent 추가)
const emit = defineEmits(['greetingEvent', 'greetingArgEvent', 'toggleEvent']);
//-----------------------------------------------------------------------
</script>

<template>
    <div class="child" :style="{backgroundColor:props.color}">
        <h3>Child 영역입니다</h3>

        <div class="div-btn">
            <button @click="$emit('greetingEvent')" :disabled="!props.isActive">
                인사해요
            </button>
        </div>
        
        <div class="div-btn">
            <button @click="emit('toggleEvent')">
                토글하기 (toggle-event emit)
            </button>
        </div>

        <div class="div-btn">
            <input type="text" v-model="greet" />

            <button @click="$emit('greetingArgEvent', greet)">
                인사해요(인자전달)
            </button>
        </div>
    </div>
</template>

<style scoped>
/* 자식 영역 배경 스타일 */
.child {
    /* background-color: rgb(210, 236, 244); */
    padding: 20px;
}

/* 버튼들과 input 주변 여백 */
.div-btn {
    margin: 10px;
}
</style>