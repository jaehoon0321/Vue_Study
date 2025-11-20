<script setup>
import { computed } from "vue";    // computed() 가져오기 — 계산된 속성

// 부모가 내려준 Props 선언
const props = defineProps({
    fruitId: String,               // 과일 고유 ID
    fruitName: String,             // 과일 이름
    isChecked: Boolean             // 체크 여부 True/False
});

// 이미지 경로를 동적으로 계산하는 computed 속성
const imgSrc = computed(() => {
    return new URL(`../../assets/${props.fruitId}.png`, import.meta.url).href;
    // props.fruitId 값에 따라 f1.png, f2.png 등 이미지 파일 경로 동적 생성
});
</script>
<!---->

<!-- html 시작 -->
 <!-- 부모로부터 받은 데이터를 이용해 하나의 과일 항목을 구성하고 표시 하는 역활 -->
<template>
    <div class="div-fruit"><!--상위 컨테이너-->

        <!--체크박스 입력부분-->
        <input 
            type="checkbox" 
            :id="fruitId"         
            :checked="isChecked"   
        >

<!-- 레이블 -->
        <label :for="fruitId">     <!-- 클릭 시 해당 checkbox 활성화 -->
            <img 
                :src="imgSrc"     
                class="img-fruit" 
                :alt="fruitName"   
            >
            {{ fruitName }}        <!-- 과일 이름 표시 -->
        </label>
    </div>
</template>

<style scoped>
.div-fruit {
    margin-bottom: 5px;
    font-size: large;
}

.img-fruit {
    width: 20px;
    margin: 0 1px 0 5px;
}
</style>
