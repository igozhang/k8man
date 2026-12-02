<script setup>
import { useRouter } from 'vue-router'
import { useSiteUI } from '../composables/useSiteUI'
import { canWrite } from '../stores/opsAuth'

const { ui } = useSiteUI()
const router = useRouter()

function onK8sDblclick() {
  if (!canWrite.value) return
  if (router.currentRoute.value.path === '/clusters') return
  router.push('/clusters')
}
</script>

<template>
  <footer class="footer">
    <div class="shell footer-inner">
      k8man · 管理与监控 <span
        class="footer-k8s"
        aria-hidden="true"
        title="双击打开集群配置"
        @dblclick.prevent="onK8sDblclick"
      >K8s</span> 集群 · v{{ ui.version }}
    </div>
  </footer>
</template>
