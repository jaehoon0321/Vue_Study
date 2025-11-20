<script setup>
// Composition API의 ref 불러오기
import { ref } from "vue";
// 자식 컴포넌트 import
import ComponentEmitEventTemplateChild from "./ComponentEmitEventTemplateChild.vue";

//----------------------------------------------------------
// 부모가 외부(App.vue 등)로부터 받을 props 정의
// viewTitle: 화면에 보여줄 제목(문자열)
defineProps({
    viewTitle: String,
});
//----------------------------------------------------------

// 부모가 관리하는 반응형 상태
// message: 자식에서 이벤트가 발생했을 때 화면에 보여줄 문장
//문제 3번 부모에서 누적 리스트 만들기 ,저장할 배열을 선언해야함
const message = ref([]); 

// 문제 5번 추가: 토글 상태 메시지를 저장할 변수
const statusMessage = ref("활성화 상태입니다");
//----------------------------------------------------------
//문제 4번 isActive 전달하여 버튼 비활성화 
const isActive = ref(true); //자식에게 전달할 true/false 전달.

//----------------------------------------------------------
// 자식이 'greetingEvent' (또는 greeting-event) 를 emit 했을 때 실행할 함수
// => 인자 없이, 고정된 문장을 message에 세팅
const greet = () => {
    console.log("인자 없는 인사 이벤트 수신: 고정 문장 출력");
};
//----------------------------------------------------------

// 자식이 'greetingArgEvent' 를 emit 하면서 값을 같이 넘겨줄 때 실행할 함수
// greet 매개변수: 자식이 올려준 문장 (payload, 데이터)
const greetArg = (messagePayload) => {
    // 전달받은 메시지가 유효한지 확인
    if(messagePayload && messagePayload.trim().length > 0){
        
        message.value.push(messagePayload);
        
        
        console.log(`메시지 누적 리스트: ${messagePayload}`); 
    }
};
//----------------------------------------------------------
//문제4번
const toggleActive = () => {
    isActive.value =!isActive.value;
    console.log(`isActive 기능:${isActive.value}`);
}

// 문제 5번 추가: 자식의 toggle-event를 받아 상태를 토글하는 함수
const handleToggleStatus = () => {
    if (statusMessage.value === "활성화 상태입니다") {
        statusMessage.value = "비활성화 상태입니다";
    } else {
        statusMessage.value = "활성화 상태입니다";
    }
    console.log(`상태 토글됨: ${statusMessage.value}`);
};


</script>

<template>
    <div>
        <h1>{{ viewTitle }}</h1>

<button @click="toggleActive" 
                :style="{ backgroundColor: isActive ? 'yellow' : 'gray', 
                        border: isActive ? '1px solid blue' : '1px solid gray',
                        padding: '10px', borderRadius: '5px' }">
            자식 버튼 활성화 상태 (현재: {{ isActive ? '활성(true)' : '비활성(false)' }})
        </button>
        <br><br>

<ComponentEmitEventTemplateChild
            v-on:greeting-event="greet"
            @greeting-arg-event="greetArg"
            color="pink"
            :is-active="isActive"
            @toggle-event="handleToggleStatus"
        />

        <hr>

        <h3 style="color: blue;">토글 상태: {{ statusMessage }}</h3>

        <h3>자식에게 받은 누적 메시지: ({{ message.length }}개)</h3> 
        
        <ul style="padding-left: 20px;
        border: 1px solid whitesmoke; 
        background-color: white; 
        padding: 15px;
        border-radius: 8px;">


            <li v-for="(msg, index) in message"  
            :key="index" 
            style="margin-bottom: 5px; 
            list-style-type: disc;">
                - {{ msg }}
            </li>


            <li v-if="message.length === 0" 
            style="color: purple; 
            list-style: none;"> 
                아직 받은 메시지가 없습니다.
            </li>
        </ul>
        
    </div>
</template>

<style scoped>

</style>