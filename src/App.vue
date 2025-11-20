<script setup>
import { ref } from 'vue';
// -----------------------PROPS주입----------------------------------
import AppPropsLiteral from './components/props/AppPropsLiteral.vue';
import AppPropsObject from './components/props/AppPropsObject.vue';

//--------------------------EVENTS주입-------------------------------
import ComponentEmitEventTemplate from './components/events/ComponentEmitEventTemplate.vue';
import ComponentEmitEventScriptSetup from './components/events/ComponentEmitEventScriptSetup.vue';



const view = ref('');
</script>


<!-- HTML코드 -->
<template>
  <div class="container">
    <!-- <TheHeading/> -->
<!-- 동적 CSS 적용 -->
    <!-- 첫번째 버튼 Props Literal -->
    <div class="menu">
      <button :class="{ active: view === 'literal' }" @click="view = 'literal'">
        <!-- Props Literal 버튼을 클릭하면 view의 값이 'literal'로 설정되고, 이 값 으로 버튼에는 active 클래스가 적용되어 활성화상태가 된다. -->
        Props Literal
        
      </button>

      <!-- 두번째 버튼 Props Object -->
      <button :class="{ active: view === 'object' }" @click="view = 'object'">
        Props Object
      </button>

      <!-- 세번째 버튼 Component Events(template) -->
      <button
        :class="{ active: view === 'template' }"
        @click="view = 'template'"
      >
        Component Events (template)
      </button>

      <!-- 네번째 버튼 Component Events(script setup) -->
      <button :class="{ active: view === 'script' }" @click="view = 'script'">
        Component Events (script setup)
      </button>
    </div>
    <AppPropsLiteral v-if="view === 'literal'" view-title="좋아하는 과일은 뭐니?" />
    <AppPropsObject v-if="view === 'object'" view-title="좋아하는 과일은 (Object data전달)"/>
    <ComponentEmitEventTemplate v-if="view === 'template'" view-title="안녕"/>
    <ComponentEmitEventScriptSetup v-if="view === 'script'" view-title="이해하기"/>
  </div>
</template>
<style scoped>
.container {
  text-align: center;
}
.menu {
  margin: 0.4rem 0;
}
button {
  margin: 0.5rem;
  padding: 0.5rem;
}
.active {
  background-color: steelblue;
  color: aliceblue;
  border: 2;
  border-radius: 5px;
}
</style>