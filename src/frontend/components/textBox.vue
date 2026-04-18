<script>
  import {mapGetters} from 'vuex'
  export default {
    computed: {
      ...mapGetters(['currentSession'])
    },
    data(){
      return {
        isBold: false,
        isItalic: false,
        fontColor: '#000000',
        showColorPicker: false
      }
    },
    methods: {
      execCommand(command, value = null) {
        document.execCommand(command, false, value);
        this.$refs.editor.focus();
      },
      toggleBold() {
        this.isBold = !this.isBold;
        this.execCommand('bold');
      },
      toggleItalic() {
        this.isItalic = !this.isItalic;
        this.execCommand('italic');
      },
      applyColor(color) {
        this.fontColor = color;
        this.execCommand('foreColor', color);
        this.showColorPicker = false;
      },
      getHtmlContent() {
        return this.$refs.editor.innerHTML;
      },
      onKeyup (e) {
        if (e.keyCode === 13 && !e.shiftKey) {
          e.preventDefault();
          const content = this.getHtmlContent().trim();
          if (content.length && content !== '<br>') {
            this.$store.dispatch('sendMsg', content);
            this.$refs.editor.innerHTML = '';
          }
        }
      },
      handleInput() {
      }
    }
  };
</script>

<template>
  <div class="text-box-container">
    <div class="toolbar">
      <button 
        type="button"
        class="toolbar-btn" 
        :class="{ active: isBold }" 
        @click="toggleBold"
        :disabled="!currentSession"
        title="粗体 (Ctrl+B)"
      >
        <strong>B</strong>
      </button>
      <button 
        type="button"
        class="toolbar-btn" 
        :class="{ active: isItalic }" 
        @click="toggleItalic"
        :disabled="!currentSession"
        title="斜体 (Ctrl+I)"
      >
        <em>I</em>
      </button>
      <div class="color-picker-wrapper">
        <button 
          type="button"
          class="toolbar-btn color-btn" 
          @click="showColorPicker = !showColorPicker"
          :disabled="!currentSession"
          title="字体颜色"
        >
          <span class="color-preview" :style="{ backgroundColor: fontColor }"></span>
          <span>A</span>
        </button>
        <div v-if="showColorPicker" class="color-picker">
          <div 
            v-for="color in ['#000000', '#ff0000', '#00ff00', '#0000ff', '#ffff00', '#ff00ff', '#00ffff', '#ff8800', '#8800ff', '#888888']"
            :key="color"
            class="color-option"
            :style="{ backgroundColor: color }"
            @click="applyColor(color)"
          ></div>
        </div>
      </div>
    </div>
    <div 
      ref="editor"
      class="editor"
      :class="{ disabled: !currentSession }"
      contenteditable="true"
      placeholder="按 Enter 发送，Shift+Enter 换行"
      @keyup="onKeyup"
      @input="handleInput"
    ></div>
  </div>
</template>

<style lang="less" scoped>
  .text-box-container {
    height: 160px;
    border-top: solid 1px #ddd;
    display: flex;
    flex-direction: column;
    background-color: #fff;

    .toolbar {
      display: flex;
      align-items: center;
      padding: 5px 10px;
      border-bottom: 1px solid #eee;
      background-color: #fafafa;

      .toolbar-btn {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 30px;
        height: 28px;
        margin-right: 5px;
        border: 1px solid #ddd;
        border-radius: 4px;
        background-color: #fff;
        cursor: pointer;
        font-size: 14px;
        transition: all 0.2s;

        &:hover:not(:disabled) {
          background-color: #e6e6e6;
          border-color: #ccc;
        }

        &:disabled {
          opacity: 0.5;
          cursor: not-allowed;
        }

        &.active {
          background-color: #19beaa;
          color: #fff;
          border-color: #19beaa;
        }

        strong, em {
          font-size: 16px;
        }
      }

      .color-picker-wrapper {
        position: relative;

        .color-btn {
          width: auto;
          padding: 0 8px;

          .color-preview {
            width: 14px;
            height: 14px;
            border-radius: 2px;
            margin-right: 4px;
            border: 1px solid #ccc;
          }
        }

        .color-picker {
          position: absolute;
          top: 100%;
          left: 0;
          margin-top: 5px;
          padding: 8px;
          background: #fff;
          border: 1px solid #ddd;
          border-radius: 4px;
          box-shadow: 0 2px 8px rgba(0,0,0,0.15);
          z-index: 100;
          display: flex;
          flex-wrap: wrap;
          width: 180px;

          .color-option {
            width: 24px;
            height: 24px;
            margin: 3px;
            border-radius: 4px;
            cursor: pointer;
            border: 1px solid #ddd;
            transition: transform 0.1s;

            &:hover {
              transform: scale(1.1);
            }
          }
        }
      }
    }

    .editor {
      flex: 1;
      padding: 10px;
      width: 100%;
      border: none;
      outline: none;
      font-family: "Microsoft Yahei", Arial, sans-serif;
      font-size: 14px;
      resize: none;
      overflow-y: auto;
      min-height: 80px;

      &.disabled {
        background-color: #f5f5f5;
        color: #999;
        cursor: not-allowed;
      }

      &:empty:before {
        content: attr(placeholder);
        color: #999;
      }

      &:focus:before {
        content: none;
      }
    }
  }
</style>
