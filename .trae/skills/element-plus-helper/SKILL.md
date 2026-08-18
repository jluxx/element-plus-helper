---
name: "element-plus-helper"
description: "基于 Element Plus 快速搭建 Vue 3 管理后台页面与复杂表单（CRUD 页面、搜索表单、表格、弹窗表单等）。当用户要求使用 Element Plus 创建页面、表单、表格、弹窗，或询问 Element Plus 组件用法时调用。"
---

# Element Plus Helper

基于 Element Plus 组件库快速搭建管理后台页面与复杂表单的辅助技能。支持 Vue 3 组合式 API（`<script setup>`）与选项式 API。

## 工作流程

1. **探测项目环境**（若项目已存在）：
   - 读取 `package.json`，确认 `element-plus` 与 `vue` 版本（Element Plus 仅支持 Vue 3.2+；Vue 2 项目应使用 Element UI）。
   - 检查是否配置了按需自动导入（`unplugin-vue-components` + `unplugin-auto-import`，查看 `vite.config.*` / `vue.config.*`）。若未配置，生成的代码无需手动 `import { ElXxx } from 'element-plus'` 时须先确认注册方式。
   - 查看现有页面代码，判断项目使用 `<script setup>` 还是选项式 API，**跟随项目既有风格**，不要混用。
2. **查阅离线文档**（本 SKILL 已内置，无需联网）：
   - 中文组件文档：`references/zh-CN/component/<组件名>.md`（中文说明 + 示例代码 + API 表格）。
   - 英文源文档：`references/en-US/component/<组件名>.md`（**API 表格含完整 enum 取值与类型声明**，中文文档中 enum 只显示类型名时以此为准）。
   - 示例源码：`references/examples/examples/<组件名>/*.vue`。
   - 指南类（安装、快速上手、国际化、主题等）：`references/zh-CN/guide/` 与 `references/en-US/guide/`。
3. **明确需求**：页面类型（列表页 / 表单页 / 详情页 / 弹窗）、字段清单、校验规则、交互行为（增删改查、导出等）。
4. **生成代码**：优先使用下方模板，按需裁剪，避免过度设计。
5. **自检**：表单校验规则完整、响应式布局合理、事件命名与组件 API 一致。

## 代码规范

- 中文界面文案；代码注释用英文（除非用户另有要求）。
- 表单统一使用 `el-form` + `:model` + `:rules` + `ref`，提交前调用 `validate()`。
- 弹窗表单在打开时重置：`dialogVisible` 变为 true 后调用 `formRef.resetFields()`（注意在 `nextTick` 或 dialog 的 `@opened` 中执行）。
- 表格分页统一组合：`el-table` + `el-pagination`，分页参数 `{ page, pageSize }`，事件 `@current-change` / `@size-change`。
- 布局使用 `el-row` + `el-col` 并配置响应式断点（`xs/sm/md/lg/xl`）。
- 最小化改动：只生成用户要求的部分，不添加多余的"增强"功能。

## 模板一：CRUD 列表页（组合式 API）

```vue
<template>
  <div class="page-container">
    <!-- Search form -->
    <el-form :model="query" inline>
      <el-form-item label="名称">
        <el-input v-model="query.name" placeholder="请输入名称" clearable @keyup.enter="handleSearch" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleSearch">查询</el-button>
        <el-button @click="handleReset">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- Toolbar -->
    <el-button type="primary" @click="handleCreate">新增</el-button>

    <!-- Table -->
    <el-table v-loading="loading" :data="tableData" border>
      <el-table-column type="index" label="#" width="60" />
      <el-table-column prop="name" label="名称" min-width="120" show-overflow-tooltip />
      <el-table-column prop="status" label="状态" width="100">
        <template #default="{ row }">
          <el-tag :type="row.status === 1 ? 'success' : 'danger'">
            {{ row.status === 1 ? '启用' : '禁用' }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column label="操作" width="160" fixed="right">
        <template #default="{ row }">
          <el-button link type="primary" @click="handleEdit(row)">编辑</el-button>
          <el-popconfirm title="确认删除？" @confirm="handleDelete(row)">
            <template #reference>
              <el-button link type="danger">删除</el-button>
            </template>
          </el-popconfirm>
        </template>
      </el-table-column>
    </el-table>

    <!-- Pagination -->
    <el-pagination
      v-model:current-page="query.page"
      v-model:page-size="query.pageSize"
      :total="total"
      :page-sizes="[10, 20, 50]"
      layout="total, sizes, prev, pager, next, jumper"
      @size-change="fetchData"
      @current-change="fetchData"
    />

    <!-- Create/Edit dialog -->
    <el-dialog v-model="dialogVisible" :title="isEdit ? '编辑' : '新增'" width="500px" @opened="resetForm">
      <el-form ref="formRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="名称" prop="name">
          <el-input v-model="form.name" placeholder="请输入名称" />
        </el-form-item>
        <el-form-item label="状态" prop="status">
          <el-switch v-model="form.status" :active-value="1" :inactive-value="0" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'

const loading = ref(false)
const submitting = ref(false)
const tableData = ref([])
const total = ref(0)
const query = reactive({ name: '', page: 1, pageSize: 10 })

// Dialog state
const dialogVisible = ref(false)
const isEdit = ref(false)
const formRef = ref(null)
const form = reactive({ name: '', status: 1 })
const rules = {
  name: [{ required: true, message: '请输入名称', trigger: 'blur' }]
}

async function fetchData() {
  loading.value = true
  try {
    // TODO: replace with real API call
    // const { data } = await api.getList(query)
    // tableData.value = data.list
    // total.value = data.total
  } finally {
    loading.value = false
  }
}

function handleSearch() {
  query.page = 1
  fetchData()
}

function handleReset() {
  query.name = ''
  handleSearch()
}

function handleCreate() {
  isEdit.value = false
  dialogVisible.value = true
}

function handleEdit(row) {
  isEdit.value = true
  Object.assign(form, row)
  dialogVisible.value = true
}

async function handleDelete(row) {
  // TODO: call delete API
  ElMessage.success('删除成功')
  fetchData()
}

function resetForm() {
  formRef.value?.resetFields()
}

function handleSubmit() {
  formRef.value.validate(async (valid) => {
    if (!valid) return
    submitting.value = true
    try {
      // TODO: call create/update API
      ElMessage.success(isEdit.value ? '编辑成功' : '新增成功')
      dialogVisible.value = false
      fetchData()
    } finally {
      submitting.value = false
    }
  })
}

fetchData()
</script>
```

## 模板二：选项式 API 等价写法要点

- `data()` 中定义 `query / form / tableData / dialogVisible` 等状态。
- 表单引用通过 `this.$refs.formRef.validate()` / `resetFields()`。
- 请求逻辑放在 `methods`，初始加载放在 `created()` 或 `mounted()`。
- 其余模板（template）部分与组合式 API 完全一致。

## 常用组件速查

| 场景 | 组件 | 关键属性/事件 |
|------|------|--------------|
| 表单 | `el-form` / `el-form-item` | `:model` `:rules` `label-width` `inline`；`prop` 必填 |
| 输入 | `el-input` / `el-input-number` | `v-model` `clearable` `maxlength` `show-word-limit` |
| 选择 | `el-select` + `el-option` | `v-model` `filterable` `remote` `:remote-method` `multiple` |
| 日期 | `el-date-picker` | `type="date/datetime/daterange"` `value-format="YYYY-MM-DD"` |
| 开关/勾选 | `el-switch` / `el-checkbox` / `el-radio` | `:active-value` `:inactive-value`；radio 用 `el-radio-group` 包裹 |
| 表格 | `el-table` + `el-table-column` | `prop` `label` `width` `fixed` `#default` 插槽自定义列 |
| 分页 | `el-pagination` | `v-model:current-page` `v-model:page-size` `:total` `layout` |
| 弹窗 | `el-dialog` | `v-model` `width` `@opened`（重置表单时机）`destroy-on-close` |
| 抽屉 | `el-drawer` | 同 dialog，适合详情/复杂表单侧滑 |
| 提示 | `ElMessage` / `ElMessageBox` / `el-popconfirm` | 操作反馈与二次确认 |
| 布局 | `el-row` / `el-col` | `:gutter` `:span` `:xs/:sm/:md/:lg` 响应式 |
| 卡片/容器 | `el-card` / `el-tabs` / `el-collapse` | 页面分区与多 Tab 表单 |
| 上传 | `el-upload` | `action` `:http-request` 自定义上传 `list-type` |
| 树/级联 | `el-tree-select` / `el-cascader` | 树形数据选择 |

## 表单校验要点

```js
const rules = {
  name: [
    { required: true, message: '请输入名称', trigger: 'blur' },
    { min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '邮箱格式不正确', trigger: 'blur' }
  ],
  date: [{ required: true, message: '请选择日期', trigger: 'change' }]
}
```

- 文本类输入用 `trigger: 'blur'`，选择类（select/date/switch）用 `trigger: 'change'`。
- 自定义校验器：`{ validator: (rule, value, callback) => {...}, trigger: 'blur' }`。
- 动态表单项的 `prop` 需写成 `prop="list.0.name"` 形式（索引路径）。

## 常见坑

- `el-dialog` 内表单 `resetFields` 需在弹窗渲染后执行（`@opened` 或 `nextTick`），否则重置的是旧值。
- `el-select` 远程搜索需同时设置 `filterable` + `remote` + `:remote-method`，且 `remote-method` 中要处理空查询。
- `el-date-picker` 提交后端时务必设置 `value-format`，否则值是 Date 对象。
- `el-table` 列宽溢出用 `show-overflow-tooltip`；固定列用 `fixed="right"`。
- 按需导入未配置时组件不生效：检查 `main.js` 是否 `app.use(ElementPlus)` 或是否配置了 unplugin 自动导入。
- 全局样式：确认已引入 `element-plus/dist/index.css`（或按需样式）。
- 中文语言包：`app.use(ElementPlus, { locale: zhCn })`，日期组件需额外配置 dayjs locale。

## 参考（离线内置文档）

本 SKILL 已内置 Element Plus 完整离线文档，**无需访问官网**（适用于内网环境）：

| 内容 | 路径 | 说明 |
|------|------|------|
| 中文组件文档 | `references/zh-CN/component/<组件名>.md` | 中文说明、示例代码、API 表格（83 个组件） |
| 英文源文档 | `references/en-US/component/<组件名>.md` | API 表格含完整 enum 取值与类型声明（enum 取值以此为准） |
| 示例源码 | `references/examples/examples/<组件名>/*.vue` | 官方示例的可运行 Vue 源码 |
| 中文指南 | `references/zh-CN/guide/*.md` | 安装、快速上手、国际化、暗黑模式、主题定制等 |
| 英文指南 | `references/en-US/guide/*.md` | 同上（英文源文档，含 changelog、SSR、迁移等） |

查阅方式：遇到不确定的组件 API 时，直接读取对应的本地 Markdown 文件（用 Read/Grep 工具），不要尝试访问 `element-plus.org`。

- 组件名与文件名一致：`form`、`table`、`dialog`、`date-picker`、`el-select` 对应 `select.md` 等。
- 中文文档中 API 表格的 `enum` 类型只显示类型名，具体取值（如 `type` 可选 `primary/success/warning/danger/info`）请查英文源文档对应表格。
