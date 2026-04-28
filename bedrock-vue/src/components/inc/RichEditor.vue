<!-- src/components/RichEditor.vue (以 element-tiptap 为例) -->
<template>
  <div class="rich-editor">
    <div v-if="loading" class="loading-placeholder">Loading Editor...</div>
    <div v-else>
      <el-tiptap v-model="content" :extensions="extensions" :locale="locale" />
    </div>
  </div>
</template>

<script>
// 1. 异步导入 element-tiptap 相关模块
// 这会告诉 webpack/vite 将这部分代码单独打包 (chunk)
const loadElementTiptap = () => import('element-tiptap');

export default {
  name: 'RichEditor',
  props: {
    value: { type: String, default: '' }
  },
  data() {
    return {
      content: this.value,
      extensions: [],
      locale: 'zh-cn',
      ElTiptapComponent: null,
      loading: true // 控制加载状态展示
    };
  },
  async created() {
    try {
      // 2. 动态加载编辑器库
      const module = await loadElementTiptap();
      const { ElTiptap, defaultExtensions } = module;
      
      // 获取组件
      this.ElTiptapComponent = ElTiptap;
      // 配置插件 (根据你之前的需求)
      this.extensions = defaultExtensions;
      
      // 加载完成，关闭loading状态并注册为局部组件
      this.loading = false;
      // 动态注册组件 (也可以使用 `components` 属性)
      this.$options.components['el-tiptap'] = ElTiptap;
    } catch (error) {
      console.error('编辑器加载失败:', error);
      this.loading = false; // 加载失败也要关闭loading，避免一直转圈
    }
  },
  watch: {
    value(newVal) {
      this.content = newVal;
    },
    content(newVal) {
      this.$emit('input', newVal);
    }
  }
};
</script>
<style lang="scss" scoped>
.loading-placeholder {
  background: #f5f5f5;
  text-align: center;
  line-height: 200px;
  min-height: 200px;
}
</style>