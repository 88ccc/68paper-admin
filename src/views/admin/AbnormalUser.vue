<template>
    <el-config-provider :locale="zhCn">

        <div class="user-list-container">
            <div class="search-bar">
                <div class="filter-list">
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.useMonths" size="large" />
                        <el-input v-model="searchForm.months" class="filter-input" />
                        <span class="filter-label">个月没有登录</span>
                    </div>
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.nameNULL" size="large" />
                        <span class="filter-label">姓名为空</span>
                    </div>
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.useBalanceh" size="large" />
                        <span class="filter-label">余额高于</span>
                        <el-input-number v-model="searchForm.balanceh" :precision="2" :step="0.1"
                            controls-position="right" class="filter-number">
                            <template #suffix>
                                <span>元</span>
                            </template>
                        </el-input-number>
                    </div>
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.useBalancel" size="large" />
                        <span class="filter-label">余额低于</span>
                        <el-input-number v-model="searchForm.balancel" :precision="2" :step="0.1"
                            controls-position="right" class="filter-number">
                            <template #suffix>
                                <span>元</span>
                            </template>
                        </el-input-number>
                    </div>
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.usePointsh" size="large" />
                        <span class="filter-label">积分高于</span>
                        <el-input-number v-model="searchForm.pointsh" :precision="2" :step="0.1"
                            controls-position="right" class="filter-number">
                            <template #suffix>
                                <span>元</span>
                            </template>
                        </el-input-number>
                    </div>
                    <div class="filter-row">
                        <el-checkbox v-model="searchForm.usePointsl" size="large" />
                        <span class="filter-label">积分低于</span>
                        <el-input-number v-model="searchForm.pointsl" :precision="2" :step="0.1"
                            controls-position="right" class="filter-number">
                            <template #suffix>
                                <span>元</span>
                            </template>
                        </el-input-number>
                    </div>
                    
                </div>

                <el-button type="primary" @click="handleSearch" class="search-btn">
                    <el-icon>
                        <Search />
                    </el-icon>
                    <span>搜索</span>
                </el-button>
            </div>

            <div class="table-container">
                <el-table :data="tableData" border stripe style="width: 100%" v-loading="loading"
                    :cell-style="{ 'padding': '8px 5px' }" :header-cell-style="{ 'padding': '10px 5px' }">
                    <el-table-column prop="id" label="用户ID" min-width="80" align="center" />
                    <el-table-column prop="tid" label="邀请人" min-width="80" align="center" />
                    <el-table-column label="帐号" min-width="140" align="center" :show-overflow-tooltip="true">
                        <template #default="scope">
                            <span v-if="scope.row.mobile">{{ scope.row.mobile }}<br /></span>
                            <span v-if="scope.row.email">{{ scope.row.email }}</span>
                        </template>
                    </el-table-column>
                    <el-table-column label="余额" min-width="100" align="center" >
                        <template #default="scope">
                            {{ scope.row.balance / 100 }}元
                        </template>
                    </el-table-column>
                    <el-table-column label="积分" min-width="100" align="center" >
                        <template #default="scope">
                            {{ scope.row.points / 100 }}元
                        </template>
                    </el-table-column>
                    <el-table-column prop="status" label="状态" min-width="100" align="center">
                        <template #default="scope">
                            <el-tag v-if="scope.row.status === 1" type="success">正常</el-tag>
                            <el-tag v-if="scope.row.status === 2" type="warning">禁用</el-tag>
                            <el-tag v-if="scope.row.status === 3" type="danger">注销</el-tag>

                        </template>
                    </el-table-column>
                    <el-table-column prop="name" label="姓名" min-width="80" align="center" />
                    <el-table-column prop="regtime" label="注册时间" min-width="140" align="center"
                        :show-overflow-tooltip="true" />
                    <el-table-column prop="logintime" label="登录时间" min-width="140" align="center"
                        :show-overflow-tooltip="true" />
                    <el-table-column prop="tips" label="备注" min-width="80" align="center" />
                </el-table>
            </div>

            <div class="pagination-container">
                <el-pagination :pager-count="5" v-model:current-page="pagination.currentPage"
                    v-model:page-size="pagination.pageSize" :page-sizes="[10, 20, 50]" :total="pagination.total"
                    layout="total, sizes, prev, pager, next" @size-change="handleSizeChange"
                    @current-change="handleCurrentChange" />
            </div>
        </div>
    </el-config-provider>
</template>

<script setup lang="ts">
import zhCn from 'element-plus/es/locale/lang/zh-cn'
import { ref, reactive, onMounted, onUnmounted } from 'vue';
import { Search } from '@element-plus/icons-vue';  // 引入搜索图标
import { paxios } from '@/utils/paxios';

// 定义搜索表单类型
interface SearchForm {
    useMonths: boolean;
    months: number;
    useBalancel: boolean;
    balancel: number;
    useBalanceh: boolean;
    balanceh: number;
    usePointsl: boolean;
    pointsl: number;
    usePointsh: boolean;
    pointsh: number;
    nameNULL: boolean;

}

// 定义分页类型
interface Pagination {
    currentPage: number;
    pageSize: number;
    total: number;
}

// 搜索表单数据
const searchForm = reactive<SearchForm>({
    useMonths: false,
    months: 0,
    useBalancel: false,
    balancel: 0,
    useBalanceh: false,
    balanceh: 0,
    usePointsl: false,
    pointsl: 0,
    usePointsh: false,
    pointsh: 0,
    nameNULL: false,
});

// 表格数据
const tableData = ref<any[]>([]);

// 加载状态
const loading = ref<boolean>(false);

// 分页数据
const pagination = reactive<Pagination>({
    currentPage: 1,
    pageSize: 10,
    total: 0
});

// 获取用户列表数据
const fetchUserList = async () => {
    try {
        let months = "";
        let balancel = "";
        let balanceh = "";
        let pointsl = "";
        let pointsh = "";
        let name = "";
        if ((!searchForm.useMonths) && (!searchForm.useBalancel) && (!searchForm.useBalanceh) && (!searchForm.usePointsl)&& (!searchForm.usePointsh) && (!searchForm.nameNULL)) {
            ElMessage.error("请至少选择一个筛选条件");
            return;
        }
        if (searchForm.useMonths) {
            if (searchForm.months > 0) {
                months = searchForm.months + "";
            } else {
                ElMessage.error("几个月没有登录，必须输入大于零的数字，或者取消前面的勾选");
                return;
            }
        }
        if (searchForm.useBalancel) {
            if (searchForm.balancel > 0) {
                balancel = Math.round(searchForm.balancel * 100) + "";
            } else {
                ElMessage.error("余额低于多少，必须输入大于零的数字，或者取消前面的勾选，可以填0.01");
                return;
            }
        }
        if (searchForm.useBalanceh) {
            if (searchForm.balanceh > 0) {
                balanceh = Math.round(searchForm.balanceh * 100) + "";
            } else {
                ElMessage.error("余额高于多少，必须输入大于零的数字，或者取消前面的勾选，可以填0.01");
                return;
            }
        }
        if (searchForm.usePointsl) {
            if (searchForm.pointsl > 0) {
                pointsl = Math.round(searchForm.pointsl * 100) + "";
            } else {
                ElMessage.error("积分低于多少，必须输入大于零的数字，或者取消前面的勾选，可以填0.01");
                return;
            }
        }
        if (searchForm.usePointsh) {
            if (searchForm.pointsh > 0) {
                pointsh = Math.round(searchForm.pointsh * 100) + "";
            } else {
                ElMessage.error("积分高于多少，必须输入大于零的数字，或者取消前面的勾选，可以填0.01");
                return;
            }
        }
        if (searchForm.nameNULL) {
            name = "1";
        }
        loading.value = true;

        const res = await paxios.post('/manage/getAbnormalUser', { months: months, balancel: balancel,balanceh: balanceh,pointsl: pointsl,pointsh: pointsh,name: name, page: pagination.currentPage, limit: pagination.pageSize });
        if (res.data.code === 0) {
            tableData.value = res.data.data;
            pagination.total = res.data.count;
        } else {
            ElMessage.error(res.data.msg);
        }
    } catch (error) {
        ElMessage.error('获取用户列表失败');
        console.error('获取用户列表错误:', error);
    } finally {
        loading.value = false;
    }
};

// 搜索按钮点击事件
const handleSearch = () => {
    // 重置页码为1
    pagination.currentPage = 1;
    fetchUserList();
};

// 分页大小改变事件
const handleSizeChange = (size: number) => {
    pagination.pageSize = size;
    fetchUserList();
};

// 当前页码改变事件
const handleCurrentChange = (page: number) => {
    pagination.currentPage = page;
    fetchUserList();
};

</script>

<style scoped>
.user-list-container {
    padding: 16px;
    background-color: #fff;
    min-height: 100vh;
    box-sizing: border-box;
    /* 确保padding不会增加总宽度 */
}

.search-bar {
    margin-bottom: 16px;
    padding: 16px;
    background-color: #f5f7fa;
    border-radius: 8px;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
}

/* 筛选项容器：手机单列，平板及以上两列 */
.filter-list {
    display: grid;
    grid-template-columns: 1fr;
    gap: 10px;
    margin-bottom: 12px;
}

/* 单个筛选项：卡片式行 */
.filter-row {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
    padding: 8px 12px;
    background-color: #fff;
    border: 1px solid #e4e7ed;
    border-radius: 6px;
    transition: border-color 0.2s, box-shadow 0.2s;
}

.filter-row:hover {
    border-color: #c0c4cc;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

/* 说明文字 */
.filter-label {
    color: #606266;
    font-size: 14px;
    white-space: nowrap;
}

/* 月份输入框 */
.filter-input {
    width: 80px;
}

/* 金额/积分输入框 */
.filter-number {
    width: 150px;
}

.filter-number :deep(.el-input__inner) {
    text-align: left;
}

/* 搜索按钮：手机占满整行，桌面自动宽度 */
.search-btn {
    width: 100%;
}

@media (max-width: 767px) {
    .filter-number {
        width: 130px;
    }
}

/* 平板及以上：筛选项两列排布，按钮右对齐 */
@media (min-width: 768px) {
    .filter-list {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
    }

    .search-btn {
        width: auto;
        min-width: 120px;
        margin-left: auto;
        display: flex;
    }
}

.table-container {
    margin-bottom: 16px;
    overflow-x: auto;
    /* 表格在小屏幕上可横向滚动 */
}

.pagination-container {
    text-align: right;
    padding-top: 8px;
}

/* 状态弹窗信息区域 */
.status-info {
    padding: 12px 16px;
    margin-bottom: 16px;
    background: #f5f7fa;
    border-radius: 8px;
}

.info-row {
    display: flex;
    align-items: center;
    padding: 5px 0;
    border-bottom: 1px solid #e4e7ed;
    margin-bottom: 5px;
}

.info-label {
    flex-shrink: 0;
    width: 80px;
    color: #909399;
    font-size: 14px;
}

.info-value {
    color: #303133;
    font-size: 14px;
    font-weight: 500;
}

/* 针对不同屏幕尺寸的额外调整 */
@media (max-width: 767px) {
    .user-list-container {
        padding: 8px;
    }

    .search-bar {
        padding: 8px;
    }
}
</style>