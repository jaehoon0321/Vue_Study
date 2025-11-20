<script setup>
import { ref } from "vue";//반응기능을 위해서 ref 를 가져옴

// 문제 2번 사용자 이름 저장 
const username = ref("");//사용자가 입력 할 username 저장 <input>태그와 연결이됨 

// 상위로 보낼 이벤트 정의
// payload 검증이 가능한 형태로 defineEmits 사용
const emit = defineEmits(['welcome-event']);
//사용자와 상호작용 할때 (즉 이벤트 발생 함수 코딩)
const sendWelcomeEvent = () => {
    //welcome-event라는 이름으로 현재 이름이 담긴 값 .value값을 보냄
    emit('welcome-event',username.value);
    //이벤트 전송후 username의 값은 '' 빈 필드를 표시 한다. 
    username.value = '';
}

</script>

<template>
    <div class="child">
        <h2>자식 컴포넌트: 이름 입력</h2>

        <div>
            <input v-model="username" placeholder="여기에 이름을 입력하세요" /> 

            <button @click="sendWelcomeEvent">
                이름전송
            </button>
        </div>
    </div>
</template>

<style scoped>
.child {
    background-color: rgb(244, 210, 236);
    padding: 20px;
}

</style>
