<!-- 부모 -->

<script setup>
import { reactive } from "vue";   // Vue의 reactive() 함수를 import — 반응형 배열/객체 생성용
import AppPropsLiteralChild from "./AppPropsLiteralChild.vue";   // 자식 컴포넌트 import


// 객체 기반 Props 선언 방식 — 더 안전하고 타입 추론 가능
const props = defineProps({ viewTitle: String });   
//props라는 재할당 불가능한 상수를 선언하고, 이 컴포넌트가 부모에게서 viewTitle (문자열 타입을 받을 것이라는
//정의(defineProps)의 결과를 그 상수에 담겠다.
// 부모로부터 viewTitle을 문자열 형태로 받을 것이라고 선언

// reactive()를 이용해 반응형 배열 생성
const fruits = reactive([
    //f1 ~f7값이 src/assets id값으로 이미지를 연결 해준것
    //id는 문자열 타입으로 이름도 문자열 타입으로 checked도 boolean ->true/false방식으로

    { id: "f1", name: "사과", checked: true },
    { id: "f2", name: "파인애플", checked: false },
    { id: "f3", name: "포도", checked: false },
    { id: "f4", name: "딸기", checked: true },
    { id: "f5", name: "아보카도", checked: false },
    { id: "f6", name: "메론", checked: false },
    { id: "f7", name: "수박", checked: true }
]);     // 과일 목록 배열 — 체크 여부 포함
</script>


<!-- HTML 시작 -->
<template>
    <div>
        <!-- div 의 그룹 논리적 분할 title 분할인거고 -->

        <h2>{{ viewTitle }}</h2>   <!-- 부모가 전달한 제목 표시 -->

        <!-- div로 한번 묶어서 내용을 한번더 묶은거고 -->

        <div class="fruits">       <!-- 과일 리스트 전체 영역 -->

            <!-- 반복문으로 자식 컴포넌트를 여러 개 렌더링 -->
            <!-- 자식호출 -->
            <AppPropsLiteralChild 
           
                v-for="fruit in fruits" 
                :key="fruit.id" 
                :fruit-id="fruit.id" 
                :fruit-name="fruit.name"
                :is-checked="fruit.checked" 
            />

            <!-- v-for반복문을 통해 fruit 를 반복을 해주고 v-for을 쓰게된다면 key속성을 함께 꼭 사용해야 됨.
            반복되는 Dom 을 고유한 id를 부여해서 정확성을 위함
            45번 라인에서 v-for="fruit in fruits"는 여러개의 과일 바구니에서 개별 과일로 하나씩 꺼내서 반복해서 처리해라. 라는 코딩. -->

        </div>
    </div>
</template>





<!-- CSS 시작 -->
<style scoped>
.fruits {
    display: inline-block;
    width: 250px;
    text-align: left;
}
</style>
