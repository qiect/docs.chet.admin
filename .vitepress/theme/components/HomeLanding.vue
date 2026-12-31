<script setup lang="ts">
import { withBase } from 'vitepress'

const logo = withBase('/logo-128.png')
const link = (path: string) => withBase(path)
</script>

<template>
  <div class="ca-landing">
    <!-- Hero -->
    <section class="ca-hero">
      <div class="ca-hero-glow" aria-hidden="true" />
      <div class="ca-container ca-hero-inner">
        <span class="ca-hero-badge">
          <span class="ca-badge-dot" />
          .NET 10 · Vue 3 · 开源免费
        </span>
        <img class="ca-hero-mark" :src="logo" alt="Chet.Admin" width="64" height="64" />
        <h1 class="ca-hero-title">Chet.Admin</h1>
        <p class="ca-hero-slogan">让企业级后台，<span>开箱即用</span></p>
        <p class="ca-hero-desc">
          后端 .NET 10 + Clean Architecture，前端 Vue 3 + Vben Admin。JWT 双令牌、RBAC
          三层权限、操作审计与通知公告，克隆下来就能跑。
        </p>
        <div class="ca-hero-actions">
          <a class="ca-btn ca-btn-primary" :href="link('/guide/quick-start')">
            快速开始<span class="ca-btn-arrow">→</span>
          </a>
          <a class="ca-btn ca-btn-ghost" :href="link('/guide/introduction')">项目简介</a>
        </div>
        <div class="ca-hero-meta">
          <span>.NET 10 / C# 14</span>
          <i />
          <span>Vue 3 / Vben Admin</span>
          <i />
          <a href="https://github.com/qiect/Chet.Admin" target="_blank" rel="noreferrer">
            GitHub 开源 →
          </a>
        </div>
      </div>

      <div class="ca-container ca-hero-preview">
        <span class="ca-float ca-float-a">RBAC · 三层权限</span>
        <span class="ca-float ca-float-b">JWT · 双令牌</span>
        <div class="ca-window">
          <div class="ca-window-bar">
            <div class="ca-window-dots"><span /><span /><span /></div>
            <div class="ca-window-title">Chet.Admin · 管理后台</div>
            <div class="ca-window-mode"><span class="ca-mode-dot" />在线运行</div>
          </div>
          <div class="ca-window-body">
            <div class="ca-source-pane">
              <div class="ca-pane-label">后端配置</div>
              <div class="ca-src">
                <div class="ca-src-line"><span class="ca-src-num">1</span><span class="ca-src-comment">// Program.cs</span></div>
                <div class="ca-src-line"><span class="ca-src-num">2</span><span class="ca-src-fn">builder</span>.Services</div>
                <div class="ca-src-line"><span class="ca-src-num">3</span>  .<span class="ca-src-fn">AddJwt</span>(options =&gt; {</div>
                <div class="ca-src-line"><span class="ca-src-num">4</span>    options.<span class="ca-src-key">AccessMinutes</span> = <span class="ca-src-str">30</span>;</div>
                <div class="ca-src-line"><span class="ca-src-num">5</span>    options.<span class="ca-src-key">RefreshDays</span> = <span class="ca-src-str">7</span>;</div>
                <div class="ca-src-line"><span class="ca-src-num">6</span>  });</div>
                <div class="ca-src-line"><span class="ca-src-num">7</span>.<span class="ca-src-fn">AddRbac</span>();</div>
                <div class="ca-src-line"><span class="ca-src-num">8</span>app.<span class="ca-src-fn">MapControllers</span>();</div>
                <div class="ca-src-line"><span class="ca-src-num">9</span>app.<span class="ca-src-fn">UseAuthentication</span>();</div>
                <div class="ca-src-line"><span class="ca-src-num">10</span>app.<span class="ca-src-fn">UseAuthorization</span>();</div>
                <div class="ca-src-line"><span class="ca-src-num">11</span> </div>
                <div class="ca-src-line"><span class="ca-src-num">12</span><span class="ca-src-comment">// dotnet run</span></div>
                <div class="ca-src-line"><span class="ca-src-num">13</span><span class="ca-src-ok">Now listening on: localhost:5000</span></div>
              </div>
            </div>
            <div class="ca-render-pane">
              <div class="ca-pane-label">管理后台</div>
              <div class="ca-page">
                <div class="ca-page-crumb">工作台 / 仪表盘</div>
                <h3>仪表盘</h3>
                <div class="ca-page-meta">Chet.Admin · 今日概览</div>
                <div class="ca-mini-stats">
                  <div><strong>128</strong><span>在线用户</span></div>
                  <div><strong>1,204</strong><span>今日操作</span></div>
                  <div><strong>36</strong><span>未读通知</span></div>
                </div>
                <div class="ca-mini-table">
                  <div class="ca-mini-row ca-mini-head"><span>用户</span><span>角色</span><span>状态</span></div>
                  <div class="ca-mini-row"><span>admin</span><span>超级管理员</span><span class="ca-tag">启用</span></div>
                  <div class="ca-mini-row"><span>operator</span><span>运营专员</span><span class="ca-tag">启用</span></div>
                  <div class="ca-mini-row"><span>auditor</span><span>审计员</span><span class="ca-tag ca-tag-muted">停用</span></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Stats -->
    <section class="ca-stats">
      <div class="ca-container ca-stats-grid">
        <div class="ca-stat"><strong>13<span>个</span></strong><span>核心功能模块</span></div>
        <div class="ca-stat"><strong>3<span>层</span></strong><span>权限防护体系</span></div>
        <div class="ca-stat"><strong>5<span>种</span></strong><span>数据权限范围</span></div>
        <div class="ca-stat"><strong>100<span>%</span></strong><span>开源可商用</span></div>
      </div>
    </section>

    <!-- 命令 / 效率 -->
    <section class="ca-efficiency">
      <div class="ca-container">
        <div class="ca-section-head ca-section-head--dark">
          <span class="ca-eyebrow">为效率而生</span>
          <h2>六行命令，从克隆到上线</h2>
          <p>环境准备、联调、配置、部署，每一步都内置了最佳实践，不需要再拼装脚手架。</p>
        </div>
        <div class="ca-key-grid">
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>dotnet run</kbd></div>
            <h3>一键启动后端</h3>
            <p>Swagger 自动生成，种子数据自动初始化，启动即可登录。</p>
          </div>
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>pnpm dev</kbd></div>
            <h3>前端秒级热更新</h3>
            <p>Vben Admin Monorepo，改完即见，不用等构建。</p>
          </div>
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>appsettings.json</kbd></div>
            <h3>配置即代码</h3>
            <p>多环境覆盖，JWT、缓存、CORS 全部集中在一处调整。</p>
          </div>
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>/api/v1</kbd></div>
            <h3>版本化接口</h3>
            <p>URL / Header / Query 三种版本识别方式，多版本平滑并存。</p>
          </div>
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>JWT</kbd><span>+</span><kbd>RBAC</kbd></div>
            <h3>认证与权限</h3>
            <p>Access + Refresh 双令牌，菜单 / 按钮 / 数据三层防护。</p>
          </div>
          <div class="ca-key-card">
            <div class="ca-keys"><kbd>docker compose up</kbd></div>
            <h3>一键部署</h3>
            <p>后端 + Redis + Nginx 全量编排，生产环境开箱即用。</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 特性 -->
    <section class="ca-section ca-features">
      <div class="ca-container">
        <div class="ca-section-head">
          <span class="ca-eyebrow">不止是权限</span>
          <h2>一整套后台开发工作流</h2>
          <p>从架构分层、权限模型到测试与部署，所有模块都在同一套约定里完成。</p>
        </div>
        <div class="ca-feature-grid">
          <a class="ca-feature" :href="link('/guide/architecture')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 3 3 8l9 5 9-5-9-5Z" />
                <path d="m3 12 9 5 9-5" />
                <path d="m3 16 9 5 9-5" />
              </svg>
            </div>
            <h3>企业级架构<span>→</span></h3>
            <p>.NET 10 + EF Core 10 + Mapster + Clean Architecture 分层，前端 Vben Admin 5.7。</p>
          </a>
          <a class="ca-feature" :href="link('/modules/permission')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 3 5 6v6c0 4 3 7 7 9 4-2 7-5 7-9V6l-7-3Z" />
                <path d="m9 12 2 2 4-4" />
              </svg>
            </div>
            <h3>完善权限体系<span>→</span></h3>
            <p>菜单路由 + 按钮权限 + 5 种数据权限范围，覆盖企业级 RBAC 全场景。</p>
          </a>
          <a class="ca-feature" :href="link('/modules/auth')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <rect x="5" y="10" width="14" height="10" rx="2" />
                <path d="M8 10V7a4 4 0 0 1 8 0v3" />
              </svg>
            </div>
            <h3>安全可靠<span>→</span></h3>
            <p>JWT 双令牌 + TokenVersion、BCrypt、限流、验证码、登录锁定与强制改密。</p>
          </a>
          <a class="ca-feature" :href="link('/modules/audit-log')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <path d="M3 12h4l2-6 4 12 2-6h6" />
              </svg>
            </div>
            <h3>可观测与审计<span>→</span></h3>
            <p>Serilog 日志、操作审计、在线用户追踪与通知公告，系统状态一目了然。</p>
          </a>
          <a class="ca-feature" :href="link('/modules/overview')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="4" width="18" height="16" rx="2" />
                <path d="M9 4v16M3 10h6" />
              </svg>
            </div>
            <h3>现代化 UI<span>→</span></h3>
            <p>基于 Vben Admin 与 Ant Design Vue，支持浅色 / 深色主题切换。</p>
          </a>
          <a class="ca-feature" :href="link('/guide/quick-start')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="4" width="18" height="16" rx="2" />
                <path d="m7 9 3 3-3 3M13 15h4" />
              </svg>
            </div>
            <h3>开箱即用<span>→</span></h3>
            <p>内置种子数据启动即可登录，Docker Compose 一键启动 API 与可选 Worker / Redis。</p>
          </a>
          <a class="ca-feature" :href="link('/backend/07-testing')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <path d="M9 3v6l-5 9a2 2 0 0 0 1.8 3h12.4A2 2 0 0 0 20 18l-5-9V3" />
                <path d="M8 3h8M8.5 14h7" />
              </svg>
            </div>
            <h3>测试与质量保障<span>→</span></h3>
            <p>架构依赖测试 + 单元 / 集成测试 + 一键冒烟脚本，守住每次改动。</p>
          </a>
          <a class="ca-feature" :href="link('/backend/12-api-versioning')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <path d="M4 7h16M4 12h10M4 17h7" />
                <circle cx="18" cy="16" r="3" />
                <path d="M18 14.5v1.5l1 1" />
              </svg>
            </div>
            <h3>API 版本控制<span>→</span></h3>
            <p>URL / Header / Query 三种版本识别与 Swagger 多版本文档，接口平滑升级。</p>
          </a>
          <a class="ca-feature" :href="link('/guide/microservices')">
            <div class="ca-feature-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="3" width="7" height="7" rx="1.5" />
                <rect x="14" y="3" width="7" height="7" rx="1.5" />
                <rect x="3" y="14" width="7" height="7" rx="1.5" />
                <rect x="14" y="14" width="7" height="7" rx="1.5" />
                <path d="M10 6.5h4M6.5 10v4M17.5 10v4M10 17.5h4" />
              </svg>
            </div>
            <h3>微服务版本<span>→</span></h3>
            <p>另提供独立仓库的微服务模板：YARP 网关 + 7 个独立服务 + RabbitMQ，契约与单体版一致。</p>
          </a>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="ca-cta">
      <div class="ca-container">
        <div class="ca-cta-card">
          <div class="ca-cta-copy">
            <span class="ca-eyebrow ca-eyebrow--light">5 分钟上手</span>
            <h2>把 Chet.Admin 跑起来</h2>
            <p>准备环境、启动前后端、登录后台，全部流程写在一篇文档里。MIT 协议，可自由商用。</p>
          </div>
          <div class="ca-cta-actions">
            <a class="ca-btn ca-btn-light" :href="link('/guide/quick-start')">快速开始</a>
            <a class="ca-btn ca-btn-outline-light" href="https://github.com/qiect/Chet.Admin" target="_blank" rel="noreferrer">GitHub</a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
