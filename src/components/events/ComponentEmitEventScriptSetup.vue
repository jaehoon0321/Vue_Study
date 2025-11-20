<script setup>
import { ref } from "vue";
//자식 컴포넌트 주입
import ComponentEmitEventScriptSetupChild from "./ComponentEmitEventScriptSetupChild.vue";

// 상위가 받는 props (App.vue에서 내려줌)
defineProps({
    viewTitle: String
});

// 하위에서 emit을 받으면 message 내용이 갱신됨
const message = ref("이름 입력시 [이름]님 환영합니다!표시되야됨.");

const welcome = (name) => {
    //자식에게서 name을 받고  -> if문을 통해서 name 이 사용한 값인지 확인 양쪽 공백을 제거 했을때 빈 문자열인지 확인하는 코드고
    //아니라면 else 이름이 정확하지 않아요가 나오게끔. 
    if(name && name.trim().length !==0){
        message.value=`[${name}]님 환영합니다`;
    }else{
        message.value ="이름이 정확하지 않아요";
    }
};

</script>

<template>
    <div>
        <!-- 상위에게 내려온 props 표시 -->
        <h1>{{ viewTitle }}</h1>

        <!-- 하위 컴포넌트에서 두 종류의 이벤트를 emit -->
        <ComponentEmitEventScriptSetupChild 
            @welcome-event="welcome"
        />

        <!-- 하위 emit 처리 결과 표시 -->
        <h3>{{ message }}</h3>
    </div>
</template>
