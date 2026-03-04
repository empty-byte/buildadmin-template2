<template>
    <template v-for="menu in props.menus">
        <template v-if="menu.children && menu.children.length > 0">
            <el-sub-menu @click="onClickSubMenu(menu)" :index="getMenuKey(menu)" :key="getMenuKey(menu)">
                <template #title>
                    <Icon color="currentColor" :name="menu.meta?.icon ? menu.meta?.icon : config.layout.menuDefaultIcon" />
                     <span>
                      <el-badge :value="menu.meta?.badge?.count" :offset="[10, 15]" :hidden="!menu.meta?.badge?.count" :type="menu.meta?.badge?.type">
                        <span>{{ menu.meta?.title ? menu.meta?.title : $t('noTitle') }}</span>
                      </el-badge>
                    </span>
                </template>
                <MenuTree :extends="{ ...props.extends, level: props.extends.level + 1 }" :menus="menu.children" />
            </el-sub-menu>
        </template>
        <template v-else>
            <el-menu-item :index="getMenuKey(menu)" :key="getMenuKey(menu)">
              <router-link :to="menu.path" class="menu-link" :title="menu.meta?.title ? menu.meta?.title : $t('noTitle')">
                <Icon color="currentColor" :name="menu.meta?.icon ? menu.meta?.icon : config.layout.menuDefaultIcon" />

                <span v-if="config.layout.menuCollapse && props.extends.level == 1 && ['Default','Classic'].indexOf(config.layout.layoutMode) !== -1">&nbsp;</span>
                <span v-else>
                  <el-badge :value="menu.meta?.badge?.count" :offset="[10, 15]" :hidden="!menu.meta?.badge?.count" :type="menu.meta?.badge?.type">
                    <span class="menu-name">{{ menu.meta?.title ? menu.meta?.title : $t('noTitle') }}</span>
                  </el-badge>
                </span>
              </router-link>
            </el-menu-item>
        </template>
    </template>
</template>

<script setup lang="ts">
import { ElNotification } from 'element-plus'
import { useI18n } from 'vue-i18n'
import type { RouteRecordRaw } from 'vue-router'
import { useConfig } from '/@/stores/config'
import { getFirstRoute, getMenuKey, onClickMenu } from '/@/utils/router'

const { t } = useI18n()
const config = useConfig()

interface Props {
    menus: RouteRecordRaw[]
    extends?: {
        level: number
        [key: string]: any
    }
}
const props = withDefaults(defineProps<Props>(), {
    menus: () => [],
    extends: () => {
        return {
            level: 1,
        }
    },
})

/**
 * sub-menu-item 被点击 - 用于单栏布局和双栏布局
 * 顶栏菜单：点击时打开第一个菜单
 * 侧边菜单（若有）：点击只展开收缩
 *
 * sub-menu-item 被点击时，也会触发到 menu-item 的点击事件，由 el-menu 内部触发，无法很好的排除，在此检查 level 值
 */
const onClickSubMenu = (menu: RouteRecordRaw) => {
    if (props.extends?.position == 'horizontal' && props.extends.level <= 1 && menu.children?.length) {
        const firstRoute = getFirstRoute(menu.children)
        if (firstRoute) {
            onClickMenu(firstRoute)
        } else {
            ElNotification({
                type: 'error',
                message: t('utils.No child menu to jump to!'),
            })
        }
    }
}
</script>

<style scoped lang="scss">
.el-sub-menu .icon,
.el-menu-item .icon {
    vertical-align: middle;
    margin-right: 5px;
    width: 24px;
    text-align: center;
    flex-shrink: 0;
}
.el-menu-item.is-active {
    background-color: v-bind('config.getColorVal("menuActiveBackground")');
}
.el-sub-menu.is-active > :deep(.el-sub-menu__title) {
    background-color: v-bind('config.getColorVal("menuActiveBackground")');
}
.menu-link {
  color: inherit;
  text-decoration: none;
  display: block; 
  width: 100%;
}
.el-menu--collapse>.el-menu-item span.menu-name{
  display: inline-block;
  height: 0;
  overflow: hidden;
  visibility: hidden;
  width: 0;
}
.ml5 {
  margin-left: 5px;
}
</style>
