<template>
    <el-card>
        <template #header>
            <div class="card-header">
                <span>默认用户</span>
            </div>
        </template>
        <el-form label-width="100px" v-loading="loading">
            <el-form-item label="默认用户ID">
                <el-input v-model="defaultAid" />
            </el-form-item>

            <el-form-item>
                <el-button type="primary" @click="onSubmit">提交</el-button>
            </el-form-item>
        </el-form>
        <template #footer>
            说明：<br />
            比如客户访问 abc.xxxx.com，其实abc没有对应的用户，那么就会用默认用户<br/>
            如果不想有默认用户，可以直接设置为 0
        </template>
    </el-card>
</template>
<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'
import { paxios } from '@/utils/paxios'
import type { StringDecoder } from 'node:string_decoder'

const loading = ref(false)
const defaultAid = ref("")




onMounted(() => {
    loading.value = true
    paxios.get("/manage/getDefaultAid").then(res => {
        if (res.data.code == 0) {
            let str = res.data.data;
           defaultAid.value = str;
        } else if (res.data.code != 10000) {
            ElMessage.error(res.data.msg);
        }
    }).catch(error => {
        console.log(error);
    }).finally(() => {
        loading.value = false
    });
})


function isIntegerUsingNumber(value:string) {

    const num = Number(value);


    return Number.isInteger(num) && num.toString() === value;


}


function onSubmit() {
    //判断数据
    let config = defaultAid.value;
    if (!isIntegerUsingNumber(config)) {
        ElMessage.error("默认用户ID必须是整数");
        return;
    }
    loading.value = true;
    paxios.post("/manage/setDefaultAid", {
        aid: config
    }).then(res => {
        if (res.data.code == 0) {
            ElMessage.success(res.data.msg);
        } else {
            ElMessage.error(res.data.msg);
        }
    }).catch(error => {
        console.log(error);
        ElMessage.error("提交失败，请稍后再试");
    }).finally(() => {
        loading.value = false
    });

}
</script>