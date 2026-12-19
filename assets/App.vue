<template>
  <div
    class="main app-shell"
    @dragenter.prevent="onDragEnter"
    @dragover.prevent
    @dragleave.prevent="onDragLeave"
    @drop.prevent="onDrop"
  >
    <header class="topbar">
      <div class="topbar-inner">
        <div class="topbar-row">
          <div class="brand">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.cloud" />
            </svg>
            <span>云匣</span>
            <span class="brand-tag">文章馆 · 素材柜</span>
          </div>
          <nav class="hall-nav" aria-label="展馆导航">
            <button class="hall-tab" :class="{ current: hall === 'overview' }" @click="setHall('overview')">总览</button>
            <button class="hall-tab" :class="{ current: hall === 'articles' }" @click="setHall('articles')">文章馆</button>
            <button class="hall-tab" :class="{ current: hall === 'media' }" @click="setHall('media')">素材柜</button>
            <button class="hall-tab" :class="{ current: hall === 'collections' }" @click="setHall('collections')">合集</button>
          </nav>
          <span class="topbar-spacer"></span>
          <div class="sort-control" role="group" aria-label="排序方式">
            <button class="sort-tab" :class="{ current: sortBy === 'time' }" @click="sortBy = 'time'">时间</button>
            <button class="sort-tab" :class="{ current: sortBy === 'name' }" @click="sortBy = 'name'">名称</button>
            <button class="sort-tab" :class="{ current: sortBy === 'size' }" @click="sortBy = 'size'">大小</button>
            <button
              class="icon-btn sort-dir-btn"
              :class="{ desc: sortDir === 'desc' }"
              @click="toggleSortDir"
              :title="sortDir === 'asc' ? '当前升序，点击降序' : '当前降序，点击升序'"
              aria-label="切换排序方向"
            >
              <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
                <path :d="ICONS.arrowUp" />
              </svg>
            </button>
          </div>
          <button
            class="icon-btn"
            :class="{ active: viewMode === 'grid' }"
            @click="viewMode = 'grid'"
            title="卡片视图"
            aria-label="卡片视图"
          >
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.grid" />
            </svg>
          </button>
          <button
            class="icon-btn"
            :class="{ active: viewMode === 'list' }"
            @click="viewMode = 'list'"
            title="列表视图"
            aria-label="列表视图"
          >
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.list" />
            </svg>
          </button>
          <button
            class="icon-btn"
            :class="{ active: manage }"
            @click="toggleManage"
            :title="manage ? '管理模式：开（再点退出）' : '管理模式：批量选择与管理'"
            aria-label="管理模式"
          >
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.tune" />
            </svg>
          </button>
          <button class="icon-btn" @click="cycleTheme" :title="themeTitle" aria-label="切换主题">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.moon" />
            </svg>
          </button>
          <div class="menu-button">
            <button class="icon-btn" @click="showMenu = true" aria-label="更多操作">
              <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
                <path :d="ICONS.dots" />
              </svg>
            </button>
            <Menu v-model="showMenu" :items="menuItems" @click="onMenuClick" />
          </div>
        </div>

        <div class="topbar-row search-crumb-row">
          <div class="search-box">
            <svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.search" />
            </svg>
            <input
              type="search"
              v-model="searchInput"
              placeholder="搜索文章、素材、合集…"
              aria-label="搜索"
            />
            <button
              v-if="searchInput"
              class="icon-btn search-clear"
              @click="clearSearch"
              aria-label="清除搜索"
            >
              <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true">
                <path :d="ICONS.close" />
              </svg>
            </button>
          </div>
          <nav class="breadcrumb" aria-label="所在目录" v-if="cwd !== ''">
          <button class="crumb" :class="{ current: cwd === '' }" @click="goTo('')">根目录</button>
          <template v-for="seg in breadcrumb" :key="seg.path">
            <svg class="crumb-sep" viewBox="0 0 24 24" width="14" height="14" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.chevron" />
            </svg>
            <button
              class="crumb"
              :class="{ current: seg.path === cwd }"
              v-text="seg.name"
              @click="goTo(seg.path)"
            ></button>
          </template>
          </nav>
        </div>
      </div>
    </header>

    <main class="content" :class="'mode-' + viewMode">
      <div class="lock-banner" v-if="privacyActive && !unlocked">
        <span>🔒 访客模式：部分内容已按隐私设置隐藏</span>
        <button class="mini-btn" @click="openAuth">输入管理口令查看全部</button>
      </div>
      <div class="state-box" v-if="loading">
        <span class="spinner"></span>
      </div>

      <div class="state-box" v-else-if="!isSearching && !folders.length && !files.length">
        <svg viewBox="0 0 24 24" width="48" height="48" fill="currentColor" aria-hidden="true">
          <path :d="ICONS.book" />
        </svg>
        <div class="state-title">馆里还空着</div>
        <div class="state-sub">
          把文章（HTML / PDF）或素材（视频 / 音频）拖进来，立刻能读、能播、能贴进 Markdown。
        </div>
      </div>

      <template v-else>
        <section class="section" v-if="hall === 'overview' && !isSearching && cwd === '' && recentItems.length">
          <div class="section-head">
            <h2 class="section-title">最近添加</h2>
            <span class="section-hint">点开即读 · 即拿即贴</span>
          </div>
          <div class="recent-strip">
            <button
              class="recent-item"
              v-for="item in recentItems"
              :key="item.key"
              @click="onRecentClick(item)"
              @contextmenu.prevent="openContextMenu(item)"
            >
              <span class="row-icon">
                <MimeIcon :content-type="fileContentType(item)" :name="item.key" :size="30" />
              </span>
              <span class="recent-name" v-text="baseTitle(item.key)"></span>
              <span class="recent-date" v-text="shortDate(item.uploaded)"></span>
            </button>
          </div>
        </section>


        <section class="section hall-index" v-if="hall === 'overview' && !isSearching">
          <div class="section-head"><h2 class="section-title">展馆目录</h2></div>
          <div class="hall-index-list">
            <button class="hall-index-row" @click="setHall('articles')">
              <span class="hall-index-num">壹</span>
              <span class="hall-index-icon"><svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true"><path :d="ICONS.book" /></svg></span>
              <span class="hall-index-name">文章馆</span>
              <span class="hall-index-desc">收藏的文章，点开即读，直链即贴</span>
              <span class="hall-index-count" v-text="articles.length + ' 篇'"></span>
              <span class="hall-index-arrow">入</span>
            </button>
            <button class="hall-index-row" @click="setHall('media')">
              <span class="hall-index-num">贰</span>
              <span class="hall-index-icon"><svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true"><path :d="ICONS.music" /></svg></span>
              <span class="hall-index-name">素材柜</span>
              <span class="hall-index-desc">写作时的音视频素材，页内可播，一键拿链接</span>
              <span class="hall-index-count" v-text="mediaShown.length + ' 条'"></span>
              <span class="hall-index-arrow">入</span>
            </button>
            <button class="hall-index-row" @click="setHall('collections')">
              <span class="hall-index-num">叁</span>
              <span class="hall-index-icon"><svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true"><path :d="ICONS.folderBig" /></svg></span>
              <span class="hall-index-name">合集</span>
              <span class="hall-index-desc">按主题分组的展馆目录</span>
              <span class="hall-index-count" v-text="foldersShown.length + ' 个'"></span>
              <span class="hall-index-arrow">入</span>
            </button>
          </div>
        </section>

        <section class="section" v-if="(hall === 'articles' || isSearching) && articles.length">
          <div class="hall-hero hall-hero-articles">
            <h2 class="hall-title">文章馆</h2>
            <p class="hall-sub">收藏的文章，点开即读，直链即贴。</p>
            <span class="hall-meta" v-text="articles.length + ' 篇'"></span>
          </div>
          <template v-for="group in groupedArticles" :key="group.label">
            <div class="group-head" v-if="group.label" v-text="group.label"></div>
            <div class="card-grid">
            <div
              v-for="file in group.items"
              :key="file.key"
              class="file-card card-article"
              :class="['spine-' + docKind(file), { selected: selection.has(file.key) }]"
              tabindex="0"
              @click="onArticleClick(file)"
              @keydown.enter.prevent="onArticleClick(file)"
              @contextmenu.prevent="openContextMenu(file)"
            >
              <button
                v-if="manage"
                class="check-btn"
                :class="{ on: selection.has(file.key) }"
                @click.stop="toggleSelect(file.key)"
                :aria-label="'选择 ' + baseTitle(file.key)"
              >
                <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true">
                  <path :d="ICONS.check" />
                </svg>
              </button>
              <div class="card-top">
                <span class="type-chip" :class="'c-' + docKind(file)" v-text="docKindLabel(file)"></span>
                <span class="path-badge" v-if="isSearching && fileDirLabel(file)" v-text="fileDirLabel(file)"></span>
              </div>
              <div class="card-title" v-text="baseTitle(file.key)"></div>

              <div class="card-meta">
                <span class="meta-time" v-text="formatTime(file.uploaded)"></span>
                <span v-text="formatSize(file.size)"></span>
              </div>
              <div class="card-actions">
                <button class="mini-btn primary-mini" @click.stop="openReading(file)">阅读</button>
                <button class="mini-btn" @click.stop="openLinkMenu(file)">链接</button>
              </div>
            </div>
            </div>
          </template>
        </section>



        <section class="section" v-if="(hall === 'media' || isSearching) && mediaShown.length">
          <div class="hall-hero hall-hero-media">
            <h2 class="hall-title">素材柜</h2>
            <p class="hall-sub">写作时的音视频素材，页内可播，一键拿链接。</p>
            <span class="hall-meta" v-text="mediaShown.length + ' 条'"></span>
          </div>
          <template v-for="group in groupedMedia" :key="group.label">
            <div class="group-head" v-if="group.label" v-text="group.label"></div>
            <div class="card-grid">
            <div
              v-for="file in group.items"
              :key="file.key"
              class="file-card card-media"
              :class="['spine-' + mediaKind(file), { selected: selection.has(file.key) }]"
              tabindex="0"
              @click="onMediaClick(file)"
              @keydown.enter.prevent="onMediaClick(file)"
              @contextmenu.prevent="openContextMenu(file)"
            >
              <button
                v-if="manage"
                class="check-btn"
                :class="{ on: selection.has(file.key) }"
                @click.stop="toggleSelect(file.key)"
                :aria-label="'选择 ' + baseTitle(file.key)"
              >
                <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true">
                  <path :d="ICONS.check" />
                </svg>
              </button>
              <div class="media-box">
                <video
                  v-if="mediaKind(file) === 'video'"
                  :src="rawRel(file)"
                  controls
                  preload="metadata"
                  @loadedmetadata="onMediaMeta($event, file)"
                ></video>
                <audio
                  v-else-if="mediaKind(file) === 'audio'"
                  :src="rawRel(file)"
                  controls
                  preload="metadata"
                  @loadedmetadata="onMediaMeta($event, file)"
                ></audio>
                <img v-else :src="rawRel(file)" loading="lazy" alt="" />
              </div>
              <div class="card-title" v-text="baseTitle(file.key)"></div>
              <div class="card-meta">
                <span class="duration" v-if="durations[file.key]" v-text="formatDuration(durations[file.key])"></span>
                <span class="meta-time" v-text="formatTime(file.uploaded)"></span>
                <span v-text="formatSize(file.size)"></span>
              </div>
              <div class="card-actions">
                <button class="mini-btn primary-mini" @click.stop="openLinkMenu(file)">拿链接</button>
              </div>
            </div>
            </div>
          </template>
        </section>



        <section class="section" v-if="(hall === 'overview' || isSearching) && othersShown.length">
          <div class="section-head">
            <h2 class="section-title">其他文件</h2>
            <span class="section-count">{{ othersShown.length }} 个</span>
          </div>
          <div class="file-rows">
            <div
              v-for="file in othersShown"
              :key="file.key"
              class="file-row"
              :class="{ selected: selection.has(file.key) }"
              tabindex="0"
              @click="onOtherClick(file)"
              @keydown.enter.prevent="onOtherClick(file)"
              @contextmenu.prevent="openContextMenu(file)"
            >
              <button
                v-if="manage"
                class="check-btn"
                :class="{ on: selection.has(file.key) }"
                style="position: static; order: -1"
                @click.stop="toggleSelect(file.key)"
                :aria-label="'选择 ' + fileName(file)"
              >
                <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true">
                  <path :d="ICONS.check" />
                </svg>
              </button>
              <span class="row-icon">
                <MimeIcon :content-type="fileContentType(file)" :name="file.key" :size="34" />
              </span>
              <span class="row-name" v-text="fileName(file)"></span>
              <span class="path-badge" v-if="isSearching && fileDirLabel(file)" v-text="fileDirLabel(file)"></span>
              <span class="row-meta">
                <span class="meta-time" v-text="formatTime(file.uploaded)"></span>
                <span v-text="formatSize(file.size)"></span>
              </span>
              <button class="mini-btn" @click.stop="openLinkMenu(file)">拿链接</button>
            </div>
          </div>
        </section>

        <section class="section" v-if="(hall === 'collections' || isSearching) && foldersShown.length">
          <div class="hall-hero hall-hero-collections">
            <h2 class="hall-title">合集</h2>
            <p class="hall-sub">按主题分组的展馆目录。</p>
            <span class="hall-meta" v-text="foldersShown.length + ' 个'"></span>
          </div>
          <div class="collection-grid">
            <div
              v-for="folder in foldersShown"
              :key="folder"
              class="file-card card-folder"
              :class="{ selected: selection.has(folder) }"
              tabindex="0"
              @click="onFolderClick(folder)"
              @keydown.enter.prevent="onFolderClick(folder)"
              @contextmenu.prevent="openContextMenu(folder)"
            >
              <button
                v-if="manage"
                class="check-btn"
                :class="{ on: selection.has(folder) }"
                @click.stop="toggleSelect(folder)"
                :aria-label="'选择 ' + folderName(folder)"
              >
                <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor" aria-hidden="true">
                  <path :d="ICONS.check" />
                </svg>
              </button>
              <span class="folder-icon">
                <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
                  <path :d="ICONS.folderBig" />
                </svg>
              </span>
              <span class="folder-name" v-text="folderName(folder)"></span>
              <span class="folder-count" v-if="folderCounts[folder] !== undefined" v-text="folderCounts[folder] + ' 项'"></span>
              <span class="path-badge" v-if="isSearching && folderDirLabel(folder)" v-text="folderDirLabel(folder)"></span>
            </div>
          </div>
        </section>

        <div class="state-box" v-if="!isSearching && !loading && hall === 'articles' && !articles.length">
          <svg viewBox="0 0 24 24" width="48" height="48" fill="currentColor" aria-hidden="true"><path :d="ICONS.book" /></svg>
          <div class="state-title">文章馆还没有文章</div>
          <div class="state-sub">把 HTML 或 PDF 拖进来，立刻能读、能贴进 Markdown。</div>
        </div>
        <div class="state-box" v-if="!isSearching && !loading && hall === 'media' && !mediaShown.length">
          <svg viewBox="0 0 24 24" width="48" height="48" fill="currentColor" aria-hidden="true"><path :d="ICONS.music" /></svg>
          <div class="state-title">素材柜还空着</div>
          <div class="state-sub">视频、音频拖进来，页内直接播、一键贴。</div>
        </div>
        <div class="state-box" v-if="!isSearching && !loading && hall === 'collections' && !foldersShown.length">
          <svg viewBox="0 0 24 24" width="48" height="48" fill="currentColor" aria-hidden="true"><path :d="ICONS.folderBig" /></svg>
          <div class="state-title">还没有合集</div>
          <div class="state-sub">用「新建文件夹」按主题把内容分组。</div>
        </div>
      </template>
    </main>

    <button class="fab" v-if="!selection.size" @click="onFabClick" aria-label="上传">
      <svg viewBox="0 0 24 24" width="24" height="24" fill="currentColor" aria-hidden="true">
        <path :d="ICONS.upload" />
      </svg>
    </button>

    <div class="batch-bar" v-if="manage && selection.size" role="toolbar" aria-label="批量操作">
      <span class="batch-count">已选 {{ selection.size }}</span>
      <button class="batch-btn" @click="selectAllVisible">
        {{ allVisibleSelected ? '取消全选' : '全选' }}
      </button>
      <button class="batch-btn" @click="batchCopyMarkdown">复制 Markdown</button>
      <button class="batch-btn" @click="openMovePicker">移动</button>
      <button class="batch-btn" :disabled="!canBatchRename" @click="batchRename">重命名</button>
      <button class="batch-btn danger" @click="batchDelete">删除</button>
      <button class="batch-btn" @click="clearSelection">取消</button>
    </div>

    <div class="upload-card" v-if="taskLabel">
      <div class="up-name" v-text="taskLabel"></div>
      <div class="up-bar">
        <div class="up-fill" :style="{ width: Math.min(100, taskProgress) + '%' }"></div>
      </div>
      <div class="up-meta">
        <span v-text="taskDetail"></span>
        <span v-text="Math.round(taskProgress) + '%'"></span>
      </div>
    </div>

    <div class="drop-overlay" v-if="isDragging">
      <div class="drop-box">松开，放进当前目录</div>
    </div>

    <div class="toast" v-if="toastText" v-text="toastText"></div>

    <UploadPopup
      v-model="showUploadPopup"
      @upload="onUploadClicked"
      @createFolder="createFolder"
    ></UploadPopup>

    <Dialog v-model="showLinkMenu">
      <div class="prompt-head" v-text="linkMenuName"></div>
      <div class="copy-rows">
        <div class="copy-row" v-for="row in linkRows" :key="row.label">
          <div class="copy-info">
            <div class="copy-label" v-text="row.label"></div>
            <div class="copy-preview" v-text="row.preview"></div>
          </div>
          <button class="btn primary copy-btn" @click="row.copy()">复制</button>
        </div>
      </div>
      <ul class="contextmenu-list">
        <li>
          <a :href="linkMenuRawRel" target="_blank"><span>原窗口打开</span></a>
        </li>
        <li>
          <a :href="linkMenuRawRel" download><span>下载</span></a>
        </li>
      </ul>
    </Dialog>

    <Dialog v-model="showContextMenu">
      <div class="contextmenu-filename" v-text="focusedName" @click.stop.prevent></div>
      <ul class="contextmenu-list">
        <template v-if="focusedIsFolder">
          <li>
            <button @click="openFocusedFolder"><span>打开合集</span></button>
          </li>
          <li>
            <button @click="copyFocusedLink"><span>复制链接</span></button>
          </li>
          <li>
            <button @click="moveFocused"><span>移动</span></button>
          </li>
          <li>
            <button class="danger" @click="deleteFocused"><span>删除</span></button>
          </li>
        </template>
        <template v-else>
          <li>
            <button @click="openFocusedLinkMenu"><span>拿链接</span></button>
          </li>
          <li v-if="classify(focusedItem) === 'article'">
            <button @click="previewFocused"><span>沉浸阅读</span></button>
          </li>
          <li>
            <a :href="focusedRawUrl" target="_blank"><span>原窗口打开</span></a>
          </li>
          <li>
            <a :href="focusedRawUrl" download><span>下载</span></a>
          </li>
          <li>
            <button @click="renameFocused"><span>重命名</span></button>
          </li>
          <li>
            <button @click="copyFocused"><span>复制</span></button>
          </li>
          <li>
            <button @click="moveFocused"><span>移动</span></button>
          </li>
          <li>
            <button class="danger" @click="deleteFocused"><span>删除</span></button>
          </li>
        </template>
      </ul>
    </Dialog>

    <Dialog v-model="showPicker">
      <div class="picker-head">移动到…</div>
      <div class="picker-filter">
        <input class="input-field" v-model="pickerFilter" placeholder="筛选目录…" aria-label="筛选目录" />
      </div>
      <div class="picker-list">
        <button
          class="picker-item"
          v-for="f in pickerFolders"
          :key="f"
          @click="pickTarget(f)"
        >
          <svg
            viewBox="0 0 24 24"
            width="20"
            height="20"
            fill="currentColor"
            style="color: var(--accent)"
            aria-hidden="true"
          >
            <path :d="ICONS.folderBig" />
          </svg>
          <span class="p-path" v-text="f === '' ? '根目录 /' : '/' + f"></span>
        </button>
        <div
          class="state-box"
          style="padding: 24px"
          v-if="!pickerLoading && !pickerFolders.length"
        >
          <div class="state-sub">没有匹配的目录，可用下方输入框手动输入</div>
        </div>
        <div class="state-box" style="padding: 24px" v-if="pickerLoading">
          <span class="spinner"></span>
        </div>
      </div>
      <div class="picker-foot">
        <input
          class="input-field"
          v-model="pickerManual"
          placeholder="或输入目标目录，如 docs/2024/"
          aria-label="手动输入目标目录"
          @keydown.enter.prevent="pickTarget(pickerManual)"
        />
        <button class="btn primary" @click="pickTarget(pickerManual)">确定</button>
      </div>
    </Dialog>

    <Dialog v-model="showPrompt">
      <div class="prompt-head" v-text="promptState.title"></div>
      <div class="prompt-body" v-if="promptState.message" v-text="promptState.message"></div>
      <input
        v-if="promptState.withInput"
        ref="promptInput"
        v-model="promptState.value"
        class="input-field prompt-input"
        :placeholder="promptState.placeholder"
        @keydown.enter.prevent="promptOk"
      />
      <div class="prompt-foot">
        <button class="btn" @click="promptCancel">取消</button>
        <button
          class="btn"
          :class="promptState.danger ? 'danger' : 'primary'"
          v-text="promptState.okText || '确定'"
          @click="promptOk"
        ></button>
      </div>
    </Dialog>

    <Dialog v-model="showAuth">
      <div class="settings-dialog">
        <div class="settings-head">管理口令</div>
        <div class="settings-desc">输入后即可上传与管理（本次会话有效）</div>
        <input
          ref="authInput"
          v-model="authInput"
          type="password"
          class="input-field"
          placeholder="管理口令"
          @keydown.enter.prevent="submitAuth"
        />
        <div class="prompt-error prompt-error-inline" v-if="authError" v-text="authError"></div>
        <div class="settings-foot">
          <button class="btn" @click="showAuth = false">取消</button>
          <button class="btn primary" @click="submitAuth">解锁</button>
        </div>
      </div>
    </Dialog>

    <Dialog v-model="showPrivacy">
      <div class="settings-dialog">
        <div class="settings-head">加密设置</div>
        <div class="settings-desc">关闭 = 访客可见；开启 = 仅管理员可见。界面层隐藏，真正的访问控制请配合 Cloudflare Access 使用。</div>
        <div class="settings-group">
          <label class="settings-row"><input type="checkbox" v-model="privacy.articles" /><span>文章馆</span></label>
          <label class="settings-row"><input type="checkbox" v-model="privacy.media" /><span>素材柜</span></label>
          <label class="settings-row"><input type="checkbox" v-model="privacy.others" /><span>其他文件</span></label>
        </div>
        <template v-if="privacyFolderList.length">
          <div class="settings-desc">指定合集（勾选 = 仅管理员可见）</div>
          <div class="settings-group settings-scroll">
            <label class="settings-row" v-for="f in privacyFolderList" :key="f">
              <input type="checkbox" :checked="privacy.folders.includes(f)" @change="togglePrivacyFolder(f)" />
              <span v-text="f"></span>
            </label>
          </div>
        </template>
        <div class="settings-foot">
          <button class="btn primary" @click="showPrivacy = false">完成</button>
        </div>
      </div>
    </Dialog>

    <Transition name="reader">
      <div class="reader" v-if="reading">
        <header class="reader-head">
          <button class="icon-btn" @click="closeReading" aria-label="返回">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor" aria-hidden="true">
              <path :d="ICONS.arrowLeft" />
            </svg>
          </button>
          <div class="reader-title" v-text="readingTitle"></div>
          <button class="mini-btn" @click="openLinkMenu(reading)">拿链接</button>
          <a class="mini-btn" :href="rawRel(reading)" target="_blank">原窗口</a>
        </header>
        <iframe class="reader-frame" :src="rawRel(reading)" :title="readingTitle"></iframe>
      </div>
    </Transition>
  </div>
</template>

<script>
import {
  generateThumbnail,
  blobDigest,
  multipartUpload,
  SIZE_LIMIT,
} from "/assets/main.mjs";
import Dialog from "./Dialog.vue";
import Menu from "./Menu.vue";
import MimeIcon from "./MimeIcon.vue";
import UploadPopup from "./UploadPopup.vue";

const ICONS = {
  cloud:
    "M19.35 10.04A7.49 7.49 0 0 0 12 4C9.11 4 6.6 5.64 5.35 8.04A5.994 5.994 0 0 0 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z",
  moon:
    "M12 3a9 9 0 1 0 9 9c0-.46-.04-.92-.1-1.36a5.389 5.389 0 0 1-4.4 2.26 5.403 5.403 0 0 1-3.14-9.8c-.44-.06-.9-.1-1.36-.1z",
  tune:
    "M3 17v2h6v-2H3zM3 5v2h6V5H3zm10 0v2h8V5h-8zM13 15h-2v2h2v2h2v-2h2v-2h-2v-2h-2v2zM3 11v2h6v-2H3zm11 0v2h8v-2h-8z",
  dots:
    "M12 8c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm0 2c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2zm0 6c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2z",
  search:
    "M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z",
  close:
    "M19 6.41 17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z",
  check: "M9 16.17 4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z",
  upload: "M9 16h6v-6h4l-7-7-7 7h4zm-4 2h14v2H5z",
  music: "M12 3v9.28a4.39 4.39 0 0 0-1.5-.28C8.01 12 6 14.01 6 16.5S8.01 21 10.5 21c2.31 0 4.2-1.75 4.45-4H15V6h4V3h-7z",
  grid: "M3 3h8v8H3zM13 3h8v8h-8zM3 13h8v8H3zM13 13h8v8h-8z",
  list: "M4 6h16v2H4zM4 11h16v2H4zM4 16h16v2H4z",
  arrowUp: "M7.41 15.41 12 10.83l4.59 4.58L18 14l-6-6-6 6z",
  arrowLeft: "M20 11H7.83l5.59-5.59L12 4l-8 8 8 8 1.41-1.41L7.83 13H20v-2z",
  chevron: "M8.59 16.59 13.17 12 8.59 7.41 10 6l6 6-6 6z",
  folderBig:
    "M10 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V8c0-1.1-.9-2-2-2h-8l-2-2z",
  book:
    "M18 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm-4 9H8c-.55 0-1-.45-1-1s.45-1 1-1h6c.55 0 1 .45 1 1s-.45 1-1 1zm-4 4H8c-.55 0-1-.45-1-1s.45-1 1-1h2c.55 0 1 .45 1 1s-.45 1-1 1z",
};

const store = {
  get(key, fallback) {
    try {
      const v = localStorage.getItem(key);
      return v === null ? fallback : v;
    } catch (e) {
      return fallback;
    }
  },
  set(key, value) {
    try {
      localStorage.setItem(key, value);
    } catch (e) {}
  },
};

function loadSort() {
  try {
    const v = JSON.parse(store.get("yx:sort", "{}"));
    if (v && ["name", "size", "time"].includes(v.by)) {
      return { by: v.by, dir: v.dir === "desc" ? "desc" : "asc" };
    }
  } catch (e) {}
  return { by: "time", dir: "desc" };
}

function loadPrivacy() {
  try {
    const v = JSON.parse(store.get("yx:privacy", "{}"));
    return {
      articles: !!v.articles,
      media: !!v.media,
      others: !!v.others,
      folders: Array.isArray(v.folders) ? v.folders : [],
    };
  } catch (e) {
    return { articles: false, media: false, others: false, folders: [] };
  }
}

const ARTICLE_EXT = [
  "html", "htm", "pdf", "txt", "md", "markdown", "doc", "docx", "rtf",
];
const VIDEO_EXT = ["mp4", "webm", "mov", "mkv", "avi", "m4v"];
const AUDIO_EXT = ["mp3", "wav", "flac", "ogg", "m4a", "aac"];
const IMAGE_EXT = [
  "jpg", "jpeg", "png", "gif", "webp", "svg", "bmp", "avif", "heic", "ico",
];

function extOf(name) {
  const lower = name.toLowerCase();
  const dot = lower.lastIndexOf(".");
  return dot >= 0 ? lower.slice(dot + 1) : "";
}

export default {
  data() {
    const savedSort = loadSort();
    return {
      ICONS,
      cwd: new URL(window.location).searchParams.get("p") || "",
      hall: new URL(window.location).searchParams.get("hall") || "overview",
      files: [],
      folders: [],
      clipboard: null,
      loading: false,
      manage: false,
      reading: null,
      sortBy: savedSort.by,
      sortDir: savedSort.dir,
      theme: store.get("yx:theme", "auto"),
      searchInput: "",
      searchQuery: "",
      searchTimer: null,
      searchGen: 0,
      searchFolders: [],
      searchFiles: [],
      searchScanning: false,
      searchScanned: 0,
      showContextMenu: false,
      showMenu: false,
      showUploadPopup: false,
      showPicker: false,
      showPrompt: false,
      showLinkMenu: false,
      linkMenuFor: null,
      focusedItem: null,
      selection: new Set(),
      promptState: {
        title: "",
        message: "",
        value: "",
        placeholder: "",
        withInput: false,
        danger: false,
        okText: "",
        _resolve: null,
      },
      pickerAll: [],
      pickerFilter: "",
      pickerManual: "",
      pickerLoading: false,
      pendingMoveKeys: [],
      uploadQueue: [],
      uploading: false,
      uploadTotal: 0,
      taskLabel: "",
      taskProgress: 0,
      taskDetail: "",
      dragDepth: 0,
      _pendingReadKey: null,
      viewMode: store.get("yx:view", "list") === "grid" ? "grid" : "list",
      authToken: (function () {
        try {
          return sessionStorage.getItem("yx:auth") || "";
        } catch (e) {
          return "";
        }
      })(),
      showAuth: false,
      authInput: "",
      authError: "",
      privacy: loadPrivacy(),
      durations: {},
      folderCounts: {},
      showPrivacy: false,
      privacyFolderList: [],
      toastText: "",
      toastTimer: null,
    };
  },

  computed: {
    unlocked() {
      return !!this.authToken;
    },

    hallLabel() {
      if (this.hall === "articles") return "文章馆";
      if (this.hall === "media") return "素材柜";
      if (this.hall === "collections") return "合集";
      return "总览";
    },

    privacyActive() {
      return (
        this.privacy.articles ||
        this.privacy.media ||
        this.privacy.others ||
        this.privacy.folders.length > 0
      );
    },

    isSearching() {
      return this.searchQuery.length > 0;
    },

    isDragging() {
      return this.dragDepth > 0;
    },

    showRoomHint() {
      return !this.isSearching && this.cwd === "" && (this.files.length > 0 || this.folders.length > 0);
    },

    breadcrumb() {
      let path = "";
      return this.cwd
        .split("/")
        .filter(Boolean)
        .map((name) => {
          path += name + "/";
          return { name, path };
        });
    },

    sortedFolders() {
      const arr = [...this.folders];
      arr.sort((a, b) =>
        this.folderName(a).localeCompare(this.folderName(b), "zh", {
          numeric: true,
        })
      );
      return this.sortDir === "desc" ? arr.reverse() : arr;
    },

    sortedFiles() {
      const arr = [...this.files];
      const dir = this.sortDir === "desc" ? -1 : 1;
      arr.sort((a, b) => {
        if (this.sortBy === "size") return (a.size - b.size) * dir;
        if (this.sortBy === "time")
          return (Date.parse(a.uploaded) - Date.parse(b.uploaded)) * dir;
        return (
          this.fileName(a).localeCompare(this.fileName(b), "zh", {
            numeric: true,
          }) * dir
        );
      });
      return arr;
    },

    articleFiles() {
      return this.sortedFiles.filter((f) => this.classify(f) === "article");
    },

    mediaFiles() {
      return this.sortedFiles.filter((f) => this.classify(f) === "media");
    },

    otherFiles() {
      return this.sortedFiles.filter((f) => this.classify(f) === "other");
    },

    articles() {
      if (this.privacy.articles && !this.unlocked) return [];
      return this.isSearching
        ? this.searchFiles.filter((f) => this.classify(f) === "article")
        : this.articleFiles;
    },

    groupedArticles() {
      return this.groupByMonth(this.articles);
    },

    mediaShown() {
      if (this.privacy.media && !this.unlocked) return [];
      return this.isSearching
        ? this.searchFiles.filter((f) => this.classify(f) === "media")
        : this.mediaFiles;
    },

    groupedMedia() {
      return this.groupByMonth(this.mediaShown);
    },

    othersShown() {
      if (this.privacy.others && !this.unlocked) return [];
      return this.isSearching
        ? this.searchFiles.filter((f) => this.classify(f) === "other")
        : this.otherFiles;
    },

    foldersShown() {
      const arr = this.isSearching ? this.searchFolders : this.sortedFolders;
      if (!this.unlocked && this.privacy.folders.length) {
        return arr.filter((f) => !this.privacy.folders.includes(f));
      }
      return arr;
    },

    recentItems() {
      if (this.cwd !== "" || this.isSearching) return [];
      return [...this.sortedFiles]
        .sort((a, b) => Date.parse(b.uploaded) - Date.parse(a.uploaded))
        .slice(0, 8);
    },

    visibleKeys() {
      return [
        ...this.foldersShown,
        ...this.articles.map((f) => f.key),
        ...this.mediaShown.map((f) => f.key),
        ...this.othersShown.map((f) => f.key),
      ];
    },

    allVisibleSelected() {
      return (
        this.visibleKeys.length > 0 &&
        this.visibleKeys.every((k) => this.selection.has(k))
      );
    },

    pickerFolders() {
      const kw = this.pickerFilter.trim().toLowerCase();
      const list = [""].concat(this.pickerAll);
      if (!kw) return list;
      return list.filter((f) => f === "" || f.toLowerCase().includes(kw));
    },
    canBatchRename() {
      if (this.selection.size !== 1) return false;
      const key = [...this.selection][0];
      return !key.endsWith("/");
    },

    menuItems() {
      const items = [
        { text: this.manage ? "退出管理模式" : "进入管理模式" },
        { text: "加密设置" },
        { text: "排序 · 时间" },
        { text: "排序 · 名称" },
        { text: "排序 · 大小" },
        { text: "粘贴", disabled: !this.clipboard },
        { text: "刷新" },
      ];
      if (this.unlocked) {
        items.push({ text: "立即锁定" });
      }
      if (this.manage) {
        items.push({ text: "全选" });
        items.push({ text: "取消选择", disabled: !this.selection.size });
      }
      return items;
    },

    focusedIsFolder() {
      return typeof this.focusedItem === "string";
    },

    focusedName() {
      if (!this.focusedItem) return "";
      return this.focusedIsFolder
        ? this.folderName(this.focusedItem)
        : this.fileName(this.focusedItem);
    },

    focusedRawUrl() {
      return this.focusedIsFolder ? "" : "/raw/" + this.focusedItem.key;
    },

    readingTitle() {
      return this.reading ? this.baseTitle(this.reading.key) : "";
    },

    linkMenuName() {
      return this.linkMenuFor ? this.fileName(this.linkMenuFor) : "";
    },

    linkMenuRawRel() {
      return this.linkMenuFor ? this.rawRel(this.linkMenuFor) : "";
    },

    linkRows() {
      const f = this.linkMenuFor;
      if (!f) return [];
      const url = this.rawUrlAbs(f);
      const t = this.baseTitle(f.key);
      const md = this.isMediaFile(f)
        ? "![" + t + "](" + url + ")"
        : "[" + t + "](" + url + ")";
      let tag;
      const k = this.mediaKind(f);
      if (k === "video") tag = '<video src="' + url + '" controls></video>';
      else if (k === "audio") tag = '<audio src="' + url + '" controls></audio>';
      else if (k === "image") tag = '<img src="' + url + '" alt="' + t + '">';
      else if (this.classify(f) === "article")
        tag = '<iframe src="' + url + '" loading="lazy"></iframe>';
      else tag = '<a href="' + url + '">' + t + "</a>";
      return [
        {
          label: "Markdown",
          preview: md,
          copy: () => this.copyText(md, "已复制 Markdown，去粘贴吧"),
        },
        {
          label: "HTML 标签",
          preview: tag,
          copy: () => this.copyText(tag, "已复制 HTML 标签"),
        },
        {
          label: "直链",
          preview: url,
          copy: () => this.copyText(url, "已复制直链"),
        },
      ];
    },

    themeTitle() {
      if (this.theme === "auto") return "主题：跟随系统（点击切换亮色）";
      if (this.theme === "light") return "主题：亮色（点击切换暗色）";
      return "主题：暗色（点击恢复跟随系统）";
    },
  },

  methods: {
    persistSort() {
      store.set("yx:sort", JSON.stringify({ by: this.sortBy, dir: this.sortDir }));
    },

    fileName(file) {
      return file.key.split("/").pop();
    },

    baseTitle(key) {
      const name = key.split("/").pop();
      const dot = name.lastIndexOf(".");
      return dot > 0 ? name.slice(0, dot) : name;
    },

    fileContentType(file) {
      return (file.httpMetadata && file.httpMetadata.contentType) || "";
    },

    classify(file) {
      const ct = this.fileContentType(file);
      const ext = extOf(file.key);
      if (ct.startsWith("video/") || ct.startsWith("audio/") || ct.startsWith("image/"))
        return "media";
      if (ct === "application/pdf" || ct === "text/html") return "article";
      if (VIDEO_EXT.includes(ext) || AUDIO_EXT.includes(ext) || IMAGE_EXT.includes(ext))
        return "media";
      if (ARTICLE_EXT.includes(ext)) return "article";
      if (ct.startsWith("text/")) return "article";
      return "other";
    },

    mediaKind(file) {
      const ct = this.fileContentType(file);
      const ext = extOf(file.key);
      if (ct.startsWith("video/") || VIDEO_EXT.includes(ext)) return "video";
      if (ct.startsWith("audio/") || AUDIO_EXT.includes(ext)) return "audio";
      if (ct.startsWith("image/") || IMAGE_EXT.includes(ext)) return "image";
      return "other";
    },

    isMediaFile(file) {
      return this.mediaKind(file) !== "other";
    },

    docKind(file) {
      const ext = extOf(file.key);
      if (ext === "html" || ext === "htm") return "html";
      if (ext === "pdf") return "pdf";
      if (ext === "md" || ext === "markdown") return "md";
      if (ext === "doc" || ext === "docx") return "doc";
      if (ext === "txt") return "txt";
      const ct = this.fileContentType(file);
      if (ct === "application/pdf") return "pdf";
      if (ct === "text/html") return "html";
      return "file";
    },

    docKindLabel(file) {
      const kind = this.docKind(file);
      if (kind === "html") return "HTML";
      if (kind === "pdf") return "PDF";
      if (kind === "md") return "MD";
      if (kind === "doc") return "DOC";
      if (kind === "txt") return "TXT";
      return extOf(file.key).toUpperCase() || "FILE";
    },

    rawRel(file) {
      return "/raw/" + file.key;
    },

    rawUrlAbs(file) {
      return new URL("/raw/" + file.key, window.location.origin).toString();
    },

    mdFor(file) {
      const url = this.rawUrlAbs(file);
      const t = this.baseTitle(file.key);
      return this.isMediaFile(file) ? "![" + t + "](" + url + ")" : "[" + t + "](" + url + ")";
    },

    mdForKey(key) {
      const ct = "";
      const ext = extOf(key);
      const url = new URL("/raw/" + key, window.location.origin).toString();
      const name = key.split("/").pop();
      const dot = name.lastIndexOf(".");
      const t = dot > 0 ? name.slice(0, dot) : name;
      const media =
        VIDEO_EXT.includes(ext) || AUDIO_EXT.includes(ext) || IMAGE_EXT.includes(ext);
      return media ? "![" + t + "](" + url + ")" : "[" + t + "](" + url + ")";
    },

    copyText(text, label) {
      const done = () => this.showToast(label);
      const fail = () => {
        try {
          const ta = document.createElement("textarea");
          ta.value = text;
          ta.style.position = "fixed";
          ta.style.opacity = "0";
          document.body.appendChild(ta);
          ta.select();
          document.execCommand("copy");
          document.body.removeChild(ta);
          done();
        } catch (e) {
          this.showToast("复制失败，请手动选择文本");
        }
      };
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done, fail);
      } else {
        fail();
      }
    },

    folderName(folder) {
      const name = folder.endsWith("/") ? folder.slice(0, -1) : folder;
      return name.split("/").pop() || "/";
    },

    folderDirLabel(folder) {
      let rel = folder.startsWith(this.cwd) ? folder.slice(this.cwd.length) : folder;
      if (rel.endsWith("/")) rel = rel.slice(0, -1);
      return rel;
    },

    fileDirLabel(file) {
      const dir = file.key.slice(0, file.key.lastIndexOf("/") + 1);
      let rel = dir.startsWith(this.cwd) ? dir.slice(this.cwd.length) : dir;
      if (rel.endsWith("/")) rel = rel.slice(0, -1);
      return rel;
    },

    groupByMonth(list) {
      if (this.sortBy !== "time") return [{ label: "", items: list }];
      const map = new Map();
      for (const f of list) {
        const d = new Date(f.uploaded);
        const label = isNaN(d.getTime())
          ? "未知时间"
          : d.getFullYear() + " 年 " + (d.getMonth() + 1) + " 月";
        if (!map.has(label)) map.set(label, []);
        map.get(label).push(f);
      }
      return [...map.entries()].map((entry) => ({ label: entry[0], items: entry[1] }));
    },

    formatSize(size) {      const units = ["B", "KB", "MB", "GB", "TB"];
      let i = 0;
      while (size >= 1024) {
        size /= 1024;
        i++;
      }
      return size.toFixed(1) + " " + units[i];
    },

    formatTime(iso) {
      const d = new Date(iso);
      if (isNaN(d.getTime())) return "";
      const p = (n) => String(n).padStart(2, "0");
      return (
        d.getFullYear() +
        "-" +
        p(d.getMonth() + 1) +
        "-" +
        p(d.getDate()) +
        " " +
        p(d.getHours()) +
        ":" +
        p(d.getMinutes())
      );
    },

    shortDate(iso) {
      const t = this.formatTime(iso);
      return t.slice(5, 10);
    },

    showToast(text) {
      this.toastText = text;
      clearTimeout(this.toastTimer);
      this.toastTimer = setTimeout(() => (this.toastText = ""), 2400);
    },

    handleAuthError() {
      this.authToken = "";
      try {
        sessionStorage.removeItem("yx:auth");
      } catch (e) {}
      delete axios.defaults.headers.common.Authorization;
      this.openAuth();
      this.showToast("需要管理口令");
    },

    onFabClick() {
      if (!this.unlocked) return this.openAuth();
      this.showUploadPopup = true;
    },

    openAuth() {
      this.authError = "";
      this.showAuth = true;
      this.$nextTick(() => {
        const el = this.$refs.authInput;
        if (el) el.focus();
      });
    },

    async submitAuth() {
      const value = this.authInput.trim();
      if (!value) {
        this.authError = "请输入管理口令";
        return;
      }
      let token = "";
      try {
        token = btoa(unescape(encodeURIComponent(value)));
      } catch (e) {
        token = "";
      }
      this.authToken = token;
      try {
        sessionStorage.setItem("yx:auth", token);
      } catch (e) {}
      axios.defaults.headers.common.Authorization = "Basic " + token;
      this.showAuth = false;
      this.authInput = "";
      this.showToast("已解锁");
    },

    lockNow() {
      this.authToken = "";
      try {
        sessionStorage.removeItem("yx:auth");
      } catch (e) {}
      delete axios.defaults.headers.common.Authorization;
      this.manage = false;
      this.clearSelection();
      this.showToast("已锁定");
    },

    async openPrivacy() {
      this.showPrivacy = true;
      this.privacyFolderList = await this.listAllFolders();
    },

    togglePrivacyFolder(folder) {
      const list = [...this.privacy.folders];
      const idx = list.indexOf(folder);
      if (idx >= 0) list.splice(idx, 1);
      else list.push(folder);
      this.privacy = { ...this.privacy, folders: list };
    },

    onMediaMeta(e, file) {
      const d = e && e.target ? e.target.duration : NaN;
      if (isFinite(d) && d > 0) {
        this.durations = { ...this.durations, [file.key]: d };
      }
    },

    formatDuration(sec) {
      const s = Math.round(sec);
      const m = Math.floor(s / 60);
      const r = s % 60;
      return m + ":" + String(r).padStart(2, "0");
    },

    async loadFolderCounts() {
      if (this.hall !== "collections") return;
      const list = this.foldersShown
        .slice(0, 12)
        .filter((f) => this.folderCounts[f] === undefined);
      for (const f of list) {
        try {
          const res = await fetch("/api/children/" + f);
          const data = await res.json();
          const count = (data.value || []).length + (data.folders || []).length;
          this.folderCounts = { ...this.folderCounts, [f]: count };
        } catch (e) {}
      }
    },

    applyTheme() {
      if (this.theme === "auto") {
        delete document.documentElement.dataset.theme;
      } else {
        document.documentElement.dataset.theme = this.theme;
      }
    },

    cycleTheme() {
      this.theme =
        this.theme === "auto"
          ? "light"
          : this.theme === "light"
          ? "dark"
          : "auto";
      store.set("yx:theme", this.theme);
      this.applyTheme();
    },

    goTo(path) {
      this.searchInput = "";
      if (path !== this.cwd) this.cwd = path;
    },

    applyTitle() {
      if (this.reading) document.title = this.baseTitle(this.reading.key) + " - 云匣文章馆";
      else if (this.hall !== "overview") document.title = this.hallLabel + " - 云匣文章馆";
      else if (this.cwd === "") document.title = "云匣 · 文章馆";
      else document.title = this.folderName(this.cwd) + " - 云匣文章馆";
    },

    setHall(value) {
      this.hall = value;
    },

    toggleSortDir() {
      this.sortDir = this.sortDir === "asc" ? "desc" : "asc";
    },

    toggleManage() {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      this.manage = !this.manage;
      if (!this.manage) this.clearSelection();
      this.showToast(this.manage ? "管理模式：可批量选择与管理" : "已退出管理模式");
    },

    toggleSelect(key) {
      const next = new Set(this.selection);
      if (next.has(key)) next.delete(key);
      else next.add(key);
      this.selection = next;
    },

    clearSelection() {
      this.selection = new Set();
    },

    selectAllVisible() {
      if (this.allVisibleSelected) {
        this.clearSelection();
        return;
      }
      this.selection = new Set(this.visibleKeys);
    },

    onFolderClick(folder) {
      if (this.manage) {
        this.toggleSelect(folder);
        return;
      }
      this.goTo(folder);
    },

    onArticleClick(file) {
      if (this.manage) {
        this.toggleSelect(file.key);
        return;
      }
      this.openReading(file);
    },

    onMediaClick(file) {
      if (this.manage) {
        this.toggleSelect(file.key);
        return;
      }
    },

    onOtherClick(file) {
      if (this.manage) {
        this.toggleSelect(file.key);
        return;
      }
      this.openLinkMenu(file);
    },

    onRecentClick(item) {
      if (this.classify(item) === "article") {
        this.openReading(item);
        return;
      }
      if (this.isMediaFile(item)) {
        this.copyText(this.mdFor(item), "已复制 Markdown，去粘贴吧");
        return;
      }
      this.openLinkMenu(item);
    },

    openContextMenu(item) {
      this.focusedItem = item;
      this.showContextMenu = true;
    },

    preview(filePath) {
      window.open(filePath);
    },

    /* ---------- 沉浸阅读 ---------- */

    openReading(file) {
      this.reading = file;
      this.syncReadUrl();
    },

    closeReading() {
      this._pendingReadKey = null;
      this.reading = null;
      this.syncReadUrl();
    },

    syncReadUrl() {
      const url = new URL(window.location);
      if (this.reading) url.searchParams.set("read", this.reading.key);
      else url.searchParams.delete("read");
      if (url.toString() !== window.location.toString()) {
        window.history.pushState(null, "", url.toString());
      }
      this.applyTitle();
    },

    fileFromKey(key) {
      return (
        this.files.find((f) => f.key === key) ||
        this.searchFiles.find((f) => f.key === key) ||
        null
      );
    },

    /* ---------- 拿链接 ---------- */

    openLinkMenu(file) {
      this.linkMenuFor = file;
      this.showLinkMenu = true;
    },

    openFocusedLinkMenu() {
      this.showContextMenu = false;
      this.openLinkMenu(this.focusedItem);
    },

    copyFocusedLink() {
      this.showContextMenu = false;
      const link = this.focusedIsFolder
        ? "/?p=" + encodeURIComponent(this.focusedItem)
        : "/raw/" + this.focusedItem.key;
      const url = new URL(link, window.location.origin).toString();
      this.copyText(url, "已复制直链");
    },

    copyFocused() {
      this.clipboard = this.focusedItem.key;
      this.showContextMenu = false;
      this.showToast("已复制，可在菜单里粘贴");
    },

    previewFocused() {
      this.showContextMenu = false;
      this.openReading(this.focusedItem);
    },

    openFocusedFolder() {
      this.showContextMenu = false;
      this.goTo(this.focusedItem);
    },

    /* ---------- 提示弹窗 ---------- */

    promptOpen(opts) {
      this.promptState = {
        title: opts.title || "",
        message: opts.message || "",
        value: opts.value || "",
        placeholder: opts.placeholder || "",
        withInput: !!opts.withInput,
        danger: !!opts.danger,
        okText: opts.okText || "确定",
        _resolve: null,
      };
      this.showPrompt = true;
      this.$nextTick(() => {
        const input = this.$refs.promptInput;
        if (input) {
          input.focus();
          input.select();
        }
      });
      return new Promise((resolve) => {
        this.promptState._resolve = resolve;
      });
    },

    promptFinish(result) {
      const resolve = this.promptState._resolve;
      this.promptState._resolve = null;
      this.showPrompt = false;
      if (resolve) resolve(result);
    },

    promptOk() {
      this.promptFinish(
        this.promptState.withInput ? this.promptState.value : true
      );
    },

    promptCancel() {
      this.promptFinish(null);
    },

    async copyPaste(source, target) {
      const uploadUrl = "/api/write/items/" + target;
      await axios.put(uploadUrl, "", {
        headers: { "x-amz-copy-source": encodeURIComponent(source) },
      });
    },

    async createFolder() {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      const name = await this.promptOpen({
        title: "新建合集",
        withInput: true,
        placeholder: "合集名称",
        okText: "创建",
      });
      if (!name) return;
      this.showUploadPopup = false;
      try {
        const uploadUrl = "/api/write/items/" + this.cwd + name + "/_$folder$";
        await axios.put(uploadUrl, "");
        this.fetchFiles();
      } catch (error) {
        this.handleAuthError();
        this.showToast("创建合集失败");
      }
    },

    fetchFiles() {
      this.files = [];
      this.folders = [];
      this.loading = true;
      fetch("/api/children/" + this.cwd)
        .then((res) => res.json())
        .then((files) => {
          this.files = files.value;
          this.folders = files.folders;
          this.loading = false;
          this.loadFolderCounts();
          const readKey = new URL(window.location).searchParams.get("read");
    if (readKey) this._pendingReadKey = readKey;
          if (readKey && this._pendingReadKey === readKey) { const f = this.fileFromKey(readKey); if (f) { this.reading = f; this._pendingReadKey = null; } }
        })
        .catch(() => {
          this.loading = false;
        });
    },

    async pasteFile() {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      if (!this.clipboard) return;
      const defaultName = this.clipboard.split("/").pop();
      const name = await this.promptOpen({
        title: "粘贴到当前目录",
        message: this.clipboard,
        withInput: true,
        value: defaultName,
        okText: "粘贴",
      });
      if (!name) return;
      try {
        await this.copyPaste(this.clipboard, this.cwd + name);
        this.clipboard = null;
        this.fetchFiles();
        this.showToast("已粘贴");
      } catch (error) {
        this.handleAuthError();
        this.showToast("粘贴失败");
      }
    },

    async removeKeys(keys) {
      for (const key of keys) {
        await axios.delete("/api/write/items/" + key);
      }
    },

    async deleteFocused() {
      if (!this.unlocked) {
        this.showContextMenu = false;
        this.openAuth();
        return;
      }
      this.showContextMenu = false;
      const isFolder = this.focusedIsFolder;
      const name = this.focusedName;
      const confirmed = await this.promptOpen({
        title: "删除",
        message: isFolder
          ? "确定要删除合集「" + name + "」吗？"
          : "确定要删除「" + name + "」吗？",
        okText: "删除",
        danger: true,
      });
      if (!confirmed) return;
      try {
        await this.removeKeys([
          isFolder ? this.focusedItem + "_$folder$" : this.focusedItem.key,
        ]);
        if (this.reading && !this.focusedIsFolder && this.reading.key === this.focusedItem.key) {
          this.closeReading();
        }
        this.fetchFiles();
        this.showToast("已删除");
      } catch (error) {
        this.handleAuthError();
        this.showToast("删除失败");
      }
    },

    async renameFocused() {
      if (!this.unlocked) {
        this.showContextMenu = false;
        this.openAuth();
        return;
      }
      this.showContextMenu = false;
      const key = this.focusedItem.key;
      const oldName = this.fileName(this.focusedItem);
      const newName = await this.promptOpen({
        title: "重命名",
        withInput: true,
        value: oldName,
        okText: "重命名",
      });
      if (!newName || newName === oldName) return;
      try {
        await this.copyPaste(key, this.cwd + newName);
        await axios.delete("/api/write/items/" + key);
        this.fetchFiles();
        this.showToast("已重命名");
      } catch (error) {
        this.handleAuthError();
        this.showToast("重命名失败");
      }
    },

    moveFocused() {
      if (!this.unlocked) {
        this.showContextMenu = false;
        this.openAuth();
        return;
      }
      this.showContextMenu = false;
      const key = this.focusedIsFolder ? this.focusedItem : this.focusedItem.key;
      this.pendingMoveKeys = [key];
      this.openPicker();
    },

    batchCopyMarkdown() {
      const lines = this.visibleKeys
        .filter((k) => this.selection.has(k) && !k.endsWith("/"))
        .map((k) => {
          const file =
            this.files.find((f) => f.key === k) ||
            this.searchFiles.find((f) => f.key === k);
          return file ? this.mdFor(file) : this.mdForKey(k);
        });
      if (!lines.length) {
        this.showToast("所选合集没有可复制的 Markdown");
        return;
      }
      this.copyText(lines.join("\n"), "已复制 " + lines.length + " 条 Markdown，去粘贴吧");
    },

    batchRename() {
      if (!this.canBatchRename) {
        this.showToast("文件夹请使用「移动」改名");
        return;
      }
      const key = [...this.selection][0];
      const file =
        this.files.find((f) => f.key === key) ||
        this.searchFiles.find((f) => f.key === key);
      if (!file) {
        this.showToast("批量重命名失败：列表中没有该文件");
        return;
      }
      this.focusedItem = file;
      this.renameFocused().then(() => this.clearSelection());
    },
    async batchDelete() {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      const count = this.selection.size;
      const confirmed = await this.promptOpen({
        title: "批量删除",
        message: "确定要删除选中的 " + count + " 项吗？",
        okText: "删除",
        danger: true,
      });
      if (!confirmed) return;
      const keys = [...this.selection].map((k) =>
        k.endsWith("/") ? k + "_$folder$" : k
      );
      try {
        await this.removeKeys(keys);
        this.showToast("已删除 " + count + " 项");
      } catch (error) {
        this.handleAuthError();
        this.showToast("部分删除失败");
      }
      this.clearSelection();
      this.fetchFiles();
    },

    async getAllItems(prefix) {
      const items = [];
      let marker = null;
      do {
        const url = new URL("/api/children/" + prefix, window.location.origin);
        if (marker) url.searchParams.set("marker", marker);
        const response = await fetch(url);
        const data = await response.json();
        items.push(...data.value);
        for (const folder of data.folders) {
          if (folder.startsWith("_$flaredrive$/")) continue;
          items.push({
            key: folder + "_$folder$",
            size: 0,
            uploaded: new Date().toISOString(),
          });
          const subItems = await this.getAllItems(folder);
          items.push(...subItems);
        }
        marker = data.marker;
      } while (marker);
      return items;
    },

    async moveOne(key, targetDir) {
      let normalized = targetDir || "";
      if (normalized && !normalized.endsWith("/")) normalized += "/";
      let marker = null;
      let sourceBase = null;
      let name;
      if (key.endsWith("_$folder$")) {
        marker = key;
        sourceBase = key.slice(0, -9);
        name = sourceBase.split("/").filter(Boolean).pop() || "";
      } else if (key.endsWith("/")) {
        marker = key + "_$folder$";
        sourceBase = key;
        name = key.slice(0, -1).split("/").pop();
      } else {
        name = key.split("/").pop();
      }
      if (marker) {
        const targetBase = normalized + name + "/";
        if (targetBase === sourceBase || targetBase.startsWith(sourceBase)) {
          throw new Error("不能移动到自身内部");
        }
        const allItems = await this.getAllItems(sourceBase);
        const total = Math.max(1, allItems.length);
        let done = 0;
        for (const item of allItems) {
          const relativePath = item.key.slice(sourceBase.length);
          await this.copyPaste(item.key, targetBase + relativePath);
          await axios.delete("/api/write/items/" + item.key);
          done++;
          this.taskProgress = (done / total) * 100;
        }
        await this.copyPaste(marker, targetBase.slice(0, -1) + "_$folder$");
        await axios.delete("/api/write/items/" + marker);
      } else {
        await this.copyPaste(key, normalized + name);
        await axios.delete("/api/write/items/" + key);
      }
    },

    async moveKeys(keys, targetDir) {
      const total = keys.length;
      let done = 0;
      let failed = 0;
      for (const key of keys) {
        const label = key.endsWith("_$folder$")
          ? this.folderName(key.slice(0, -9))
          : key.endsWith("/")
          ? key.slice(0, -1).split("/").pop()
          : key.split("/").pop();
        this.taskLabel = "移动 " + label;
        this.taskDetail = done + 1 + " / " + total;
        this.taskProgress = (done / total) * 100;
        try {
          await this.moveOne(key, targetDir);
        } catch (error) {
          failed++;
          this.handleAuthError();
        }
        done++;
        this.taskProgress = (done / total) * 100;
      }
      this.taskLabel = "";
      this.taskProgress = 0;
      this.taskDetail = "";
      this.clearSelection();
      this.fetchFiles();
      this.showToast(failed ? "移动完成，" + failed + " 项失败" : "移动完成");
    },

    async listAllFolders() {
      const out = [];
      const queue = [""];
      let visited = 0;
      while (queue.length && visited < 400) {
        const prefix = queue.shift();
        visited++;
        let data;
        try {
          const res = await fetch("/api/children/" + prefix);
          if (!res.ok) continue;
          data = await res.json();
        } catch (e) {
          continue;
        }
        for (const folder of data.folders || []) {
          if (folder.startsWith("_$flaredrive$/")) continue;
          out.push(folder);
          queue.push(folder);
        }
      }
      return out;
    },

    async openPicker() {
      this.pickerFilter = "";
      this.pickerManual = "";
      this.pickerAll = [];
      this.pickerLoading = true;
      this.showPicker = true;
      this.pickerAll = await this.listAllFolders();
      this.pickerLoading = false;
    },

    openMovePicker() {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      this.pendingMoveKeys = [...this.selection];
      this.openPicker();
    },

    pickTarget(target) {
      let dir = (target || "").trim();
      if (dir && !dir.endsWith("/")) dir += "/";
      this.showPicker = false;
      const keys = this.pendingMoveKeys;
      this.pendingMoveKeys = [];
      if (!keys.length) return;
      this.moveKeys(keys, dir);
    },

    clearSearch() {
      this.searchInput = "";
    },

    startSearch() {
      const query = this.searchInput.trim().toLowerCase();
      this.searchQuery = query;
      this.searchGen++;
      const gen = this.searchGen;
      this.searchFolders = [];
      this.searchFiles = [];
      this.searchScanning = false;
      if (!query) return;
      this.searchFolders = this.folders.filter((f) =>
        this.folderName(f).toLowerCase().includes(query)
      );
      this.searchFiles = this.files.filter((f) =>
        this.fileName(f).toLowerCase().includes(query)
      );
      if (query.length < 2) return;
      this.runScan(gen, query);
    },

    async runScan(gen, query) {
      const queue = [...this.folders];
      let visited = 0;
      const seenFiles = new Set(this.searchFiles.map((f) => f.key));
      const seenFolders = new Set(this.searchFolders);
      this.searchScanning = true;
      this.searchScanned = 0;
      const worker = async () => {
        while (this.searchGen === gen) {
          const folder = queue.shift();
          if (
            folder === undefined ||
            visited >= 400 ||
            this.searchFiles.length >= 600
          )
            break;
          visited++;
          let data;
          try {
            const res = await fetch("/api/children/" + folder);
            if (!res.ok) continue;
            data = await res.json();
          } catch (e) {
            continue;
          }
          if (this.searchGen !== gen) return;
          this.searchScanned = visited;
          for (const f of data.value || []) {
            const n = this.fileName(f).toLowerCase();
            if (n.includes(query) && !seenFiles.has(f.key)) {
              seenFiles.add(f.key);
              this.searchFiles.push(f);
            }
          }
          for (const fo of data.folders || []) {
            if (fo.startsWith("_$flaredrive$/")) continue;
            const n = this.folderName(fo).toLowerCase();
            if (n.includes(query) && !seenFolders.has(fo)) {
              seenFolders.add(fo);
              this.searchFolders.push(fo);
            }
            queue.push(fo);
          }
        }
      };
      await Promise.all([worker(), worker(), worker(), worker()]);
      if (this.searchGen === gen) this.searchScanning = false;
    },

    onDrop(ev) {
      this.dragDepth = 0;
      let files;
      if (ev.dataTransfer.items) {
        files = [...ev.dataTransfer.items]
          .filter((item) => item.kind === "file")
          .map((item) => item.getAsFile());
      } else files = ev.dataTransfer.files;
      this.uploadFiles(files);
    },

    onDragEnter(ev) {
      if (
        ev.dataTransfer &&
        [...(ev.dataTransfer.types || [])].includes("Files")
      ) {
        this.dragDepth++;
      }
    },

    onDragLeave() {
      this.dragDepth = Math.max(0, this.dragDepth - 1);
    },

    onUploadClicked(fileElement) {
      if (!fileElement.value) return;
      this.uploadFiles(fileElement.files);
      this.showUploadPopup = false;
      fileElement.value = null;
    },

    uploadFiles(files) {
      if (!this.unlocked) {
        this.openAuth();
        return;
      }
      if (this.cwd && !this.cwd.endsWith("/")) this.cwd += "/";
      const uploadTasks = Array.from(files)
        .filter(Boolean)
        .map((file) => ({ basedir: this.cwd, file }));
      if (!uploadTasks.length) return;
      this.uploadQueue.push(...uploadTasks);
      this.uploadTotal = this.uploadQueue.length;
      setTimeout(() => this.processUploadQueue());
    },

    async processUploadQueue() {
      if (this.uploading) return;
      this.uploading = true;
      const uploadedKeys = [];
      try {
        while (this.uploadQueue.length) {
          const task = this.uploadQueue.shift();
          this.taskLabel = "上传 " + task.file.name;
          this.taskDetail =
            "第 " +
            (this.uploadTotal - this.uploadQueue.length) +
            " / " +
            this.uploadTotal +
            " 个";
          this.taskProgress = 0;
          const ok = await this.uploadOne(task);
          if (ok) uploadedKeys.push(task.basedir + task.file.name);
        }
      } finally {
        this.uploading = false;
        this.uploadTotal = 0;
        this.taskLabel = "";
        this.taskProgress = 0;
        this.taskDetail = "";
        this.fetchFiles();
        if (uploadedKeys.length) {
          const md = uploadedKeys.map((k) => this.mdForKey(k)).join("\n");
          this.copyText(md, "已复制 Markdown（" + uploadedKeys.length + " 个），去粘贴吧");
        } else {
          this.showToast("上传完成");
        }
      }
    },

    async uploadOne({ basedir, file }) {
      let thumbnailDigest = null;
      if (file.type.startsWith("image/") || file.type === "video/mp4") {
        try {
          const thumbnailBlob = await generateThumbnail(file);
          const digestHex = await blobDigest(thumbnailBlob);
          const thumbnailUploadUrl =
            "/api/write/items/_$flaredrive$/thumbnails/" + digestHex + ".png";
          try {
            await axios.put(thumbnailUploadUrl, thumbnailBlob);
            thumbnailDigest = digestHex;
          } catch (error) {
            this.handleAuthError();
          }
        } catch (error) {
          console.log("Generate thumbnail failed");
        }
      }
      try {
        const uploadUrl = "/api/write/items/" + basedir + file.name;
        const headers = {};
        const onUploadProgress = (progressEvent) => {
          this.taskProgress = (progressEvent.loaded * 100) / progressEvent.total;
        };
        if (thumbnailDigest) headers["fd-thumbnail"] = thumbnailDigest;
        if (file.size >= SIZE_LIMIT) {
          await multipartUpload(basedir + file.name, file, {
            headers,
            onUploadProgress,
          });
        } else {
          await axios.put(uploadUrl, file, { headers, onUploadProgress });
        }
        return true;
      } catch (error) {
        this.handleAuthError();
        console.log("Upload " + file.name + " failed", error);
        this.showToast("上传 " + file.name + " 失败");
        return false;
      }
    },

    onMenuClick(text) {
      if (text === "加密设置") {
        if (!this.unlocked) return this.openAuth();
        return this.openPrivacy();
      }
      if (text === "立即锁定") return this.lockNow();
      if (text.startsWith("排序 · ")) {
        const map = { "排序 · 时间": "time", "排序 · 名称": "name", "排序 · 大小": "size" };
        this.sortBy = map[text] || this.sortBy;
        return;
      }
      if (text === "进入管理模式" || text === "退出管理模式")
        return this.toggleManage();
      if (text === "粘贴") return this.pasteFile();
      if (text === "刷新") {
        this.fetchFiles();
        this.showToast("已刷新");
        return;
      }
      if (text === "全选") return this.selectAllVisible();
      if (text === "取消选择") return this.clearSelection();
    },
  },

  watch: {
    cwd: {
      handler() {
        this.fetchFiles();
        const url = new URL(window.location);
        if ((url.searchParams.get("p") || "") !== this.cwd) {
          this.cwd
            ? url.searchParams.set("p", this.cwd)
            : url.searchParams.delete("p");
          window.history.pushState(null, "", url.toString());
        }
        if (!this.reading) {
          this.applyTitle();
        }
        this.clearSelection();
      },
      immediate: true,
    },

    reading(file) {
      if (file) {
        const url = new URL(window.location);
        url.searchParams.set("read", file.key);
        if (url.toString() !== window.location.toString()) {
          window.history.pushState(null, "", url.toString());
        }
      } else {
        const url = new URL(window.location);
        url.searchParams.delete("read");
        if (url.toString() !== window.location.toString()) {
          window.history.pushState(null, "", url.toString());
        }
      }
      this.applyTitle();
    },

    searchInput() {
      clearTimeout(this.searchTimer);
      this.searchTimer = setTimeout(() => this.startSearch(), 300);
    },

    viewMode(value) {
      store.set("yx:view", value);
    },

    privacy: {
      handler(value) {
        store.set("yx:privacy", JSON.stringify(value));
      },
      deep: true,
    },

    hall(value) {
      const url = new URL(window.location);
      const current = url.searchParams.get("hall") || "overview";
      if (current !== value) {
        value === "overview"
          ? url.searchParams.delete("hall")
          : url.searchParams.set("hall", value);
        window.history.pushState(null, "", url.toString());
      }
      this.clearSelection();
      this.applyTitle();
      this.loadFolderCounts();
    },

    sortBy() {
      this.persistSort();
    },

    sortDir() {
      this.persistSort();
    },

    showPrompt(open) {
      if (!open && this.promptState._resolve) {
        const resolve = this.promptState._resolve;
        this.promptState._resolve = null;
        resolve(null);
      }
    },
  },

  created() {
    this.applyTheme();
    if (this.authToken) {
      axios.defaults.headers.common.Authorization = "Basic " + this.authToken;
    }
    const readKey = new URL(window.location).searchParams.get("read");
    if (readKey) this._pendingReadKey = readKey;
    if (readKey) {
      const tryFind = () => {
        const f = this.fileFromKey(readKey);
        if (this._pendingReadKey !== readKey) return; if (f) { this.reading = f; this._pendingReadKey = null; }
      };
      this.$nextTick(tryFind);
      setTimeout(tryFind, 800);
    }
    window.addEventListener("popstate", (ev) => {
      const searchParams = new URL(window.location).searchParams;
      if (searchParams.get("p") !== this.cwd)
        this.cwd = searchParams.get("p") || "";
      const hallParam = searchParams.get("hall") || "overview";
      if (hallParam !== this.hall) this.hall = hallParam;
      const readKey = searchParams.get("read");
      this.reading = readKey ? this.fileFromKey(readKey) : null;
    });
  },

  beforeUnmount() {
    clearTimeout(this.toastTimer);
    clearTimeout(this.searchTimer);
  },

  components: {
    Dialog,
    Menu,
    MimeIcon,
    UploadPopup,
  },
};
</script>
