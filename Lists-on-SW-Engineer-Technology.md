[[/images/ghwiki-header-img16.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

> [!IMPORTANT]  
> Page is a WIP

A few lists collating interesting developer-oriented technologies, found tucked away in random Reddit posts/comments, or recommended in Youtube videos/comments. Some I have used, many I have not. so far.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Front-end](#front-end)
  - [Desktop \& Web UI Frameworks (Python)](#desktop--web-ui-frameworks-python)
  - [UI Frameworks \& Component Libraries](#ui-frameworks--component-libraries)
  - [Desktop GUI Components](#desktop-gui-components)
  - [UI Libraries \& Tools](#ui-libraries--tools)
  - [UI/Code Generators \& App Scaffolding](#uicode-generators--app-scaffolding)
- [Back-end](#back-end)
  - [Desktop (Cross-Platform Enabling)](#desktop-cross-platform-enabling)
  - [Libraries \& Tools](#libraries--tools)
- [Miscellaneous](#miscellaneous)
  - [Testing](#testing)
  - [Documentation Platforms](#documentation-platforms)
  - [Cloud IDEs, Environments as a Service (EAAS) (Containers \& Cloud Systems)](#cloud-ides-environments-as-a-service-eaas-containers--cloud-systems)
  - [AI \& LLM Development Libraries](#ai--llm-development-libraries)
  - [Standalone Technology](#standalone-technology)
- [Note Todo](#note-todo)
  - [Completed ToDo Items](#completed-todo-items)

***

## Front-end

### Desktop & Web UI Frameworks (Python)

| SYSTEM NAME                                                  | LANGUAGE | GROUPING      | DESCRIPTION |
|:------------------------------------------------------------ |:-------- |:------------- |:----------- |
| [Blessings](https://github.com/erikrose/blessings)           | Python   | Terminal/CLI  | A Python wrapper lib for ncurses |
| [Bubbletea](https://github.com/charmbracelet/bubbletea)      | Go       | Terminal/CLI  | By CharmBracelet. Based on Elm, for functional and stateful TUI apps |
| [Curses](https://docs.python.org/3/howto/curses.html)        | Python   | Terminal/CLI  | Library for terminal app creation. |
| [Notcurses](https://github.com/dankamongmen/notcurses)       | Python   | Terminal/CLI  | Bold character graphics/TUI library for C and Python |
| [Rich](https://github.com/Textualize/rich)                   | Python   | Terminal/CLI  | Library for rich text formatting in the terminal |
| [Textual](https://textual.textualize.io)                     | Python   | Terminal/CLI  | AppDev framework to enable Terminal Python UIs |
| [Typer](https://typer.tiangolo.com/)                         | Python   | Terminal/CLI  | Terminal app creation, by the maker of FastAPI |
| [Unicurses](https://github.com/unicurses/unicurses)          | Python   | Terminal/CLI  | aimed at providing the Curses functionality on all operating systems |
|:------------                                                 |:-------- |:------------- |:----------- |
| [DelphiFMX](https://github.com/Embarcadero/DelphiFMX4Python) | Python   | Desktop       | By Embarcadero, cross platform GUI library |
| [Eel](https://github.com/python-eel/Eel)                     | Python   | Desktop       | Library for making simple Electron-like HTML/JS GUI app |
| [FlaskWebGUI](https://github.com/ClimenteA/flaskwebgui)      | Python   | Desktop       | (_despite the name_) Create desktop applications with Flask, FastAPI, or Django |
| [PyGObject](https://gnome.pages.gitlab.gnome.org/pygobject)  | Python   | Desktop       | Python and Linux apps |
| [PyWebView](https://github.com/r0x0r/pywebview)              | Python   | Desktop       | Build GUI for your Python program with JavaScript, HTML, and CSS |
| [Toga](https://github.com/beeware/toga)                      | Python   | Desktop       | Native UI framework |
|:------------                                                 |:-------- |:------------- |:----------- |
| [Dash](https://dash.plotly.com/)                             | Python   | Desktop & Web | Data Apps & Dashboards for Python. No JavaScript Required |
| [DearPyGUI](https://github.com/hoffstadt/DearPyGui)          | Python   | Desktop & Web | Bitmap-styled, fully featured GUI framework |
| [Fast HTML](https://github.com/AnswerDotAI/fasthtml)         | Python   | Desktop & Web | By Answers.ai. Python only tool to enable quick web app development |
| [Flet](https://flet.dev)                                     | Python   | Desktop & Web | Create web, mobile and desktop apps using Flutter |
| [NiceGUI](https://nicegui.io)                                | Python   | Desktop & Web | Fully featured desktop and web-based UI |
| [Rio](https://rio.dev)                                       | Python   | Desktop & Web | Full-Stack in pure Python. No HTML, CSS needed |
| [Slint](https://slint.dev)                                   | Python?  | Desktop & Web | - |
| [Trame](https://github.com/kitware/trame)                    | Python   | Desktop & Web | Targetted at complex web apps, especially visualisations / rendering models |
|:------------                                                 |:-------- |:------------- |:----------- |
| [Bottle](https://bottlepy.org/docs/dev)                      | Python   | Web           | Very lightweight web framework |
| [Brython](https://brython.info)                              | Python   | Web           | Replace JS as your web scripting language |
| [Falcon](https://github.com/falconry/falcon)                 | Python   | Web           | WSGI API and microservices framework |
| [Fast API](https://fastapi.tiangolo.com)                     | Python   | Web           | Modern, high-performance, web framework for building APIs |
| [Fast UI](https://github.com/pydantic/FastUI)                | Python   | Web           | Build React web app UI defined by declarative Python code  |
| [Flask](https://github.com/pallets/flask/)                   | Python   | Web           | The popular, lightweight, micro framework for web app API  |
| [HyperDiv](https://hyperdiv.io)                              | Python   | Web           | Python tool for reactive browser UI apps |
| [Lona Web](https://lona-web.org/)                            | Python   | Web           | Web app framework |
| [Mesop](https://github.com/google/mesop)                     | Python   | Web           | By Google (for internal team use). Python-based UI framework |
| [Pyramid](https://trypyramid.com)                            | Python   | Web           | Lighter than Django, heavier than Flask |
| [PyFire](https://pyfyre.netlify.app)                         | Python   | Web           | Python UI framework for reactive web user interfaces |
| [PyScript](https://github.com/pyscript/pyscript)             | Python   | Web           | Enables Python apps/tools made to work in web browsers |
| [PyWebIO](https://github.com/pywebio/PyWebIO)                | Python   | Web           | Low code web framework |
| [Quart](https://github.com/pallets/quart)                    | Python   | Web           | Async micro framework for web apps, related to Flask |
| [ReactPy](https://reactpy.dev)                               | Python   | Web           | Package for making user interfaces (UI) |
| [Reflex](https://reflex.dev)                                 | Python   | Web           | Framework including ready-made components for web apps  |
| [Sanic](https://sanic.dev/en/)                               | Python   | Web           | Asynchronous web framework |
| [Solara](https://solara.dev)                                 | Python   | Web           | Jupyter and web application framework |
| [Skulpt](https://github.com/skulpt/skulpt)                   | Python   | Web           | Run full Python in a browser (Brython is a subset) |
| [Starlette](https://www.starlette.io)                        | Python   | Web           | Lightweight ASGI framework/toolkit, for async web services |
| [Streamlit](https://streamlit.io)                            | Python   | Web           | Turn data scripts into shareable a web app |
| [Taipy](https://taipy.io)                                    | Python   | Web           | Data & AI web application builder, similar to Streamlit |
| [TinyPy](http://www.tinypy.org/)                             | Python   | Web           | Python in a 64Kb file!!! | 
| [Wave](https://github.com/h2oai/wave)                        | Python   | Web           | Enables creating realtime analytic web apps / dashboards for Python |
|:------------                                                 |:-------- |:------------- |:----------- |

### UI Frameworks & Component Libraries

| SYSTEM NAME                                                        | LANGUAGE | GROUPING   | DESCRIPTION                                                  |
|:-------------------------------------------------------------------|:-------- |:-----------|:------------------------------------------------------------ |
| [98](https://jdan.github.io/98.css)                                | CSS      | Framework  | Replicate the look of Windows 98                             |
| [Atomizer](https://github.com/acss-io/atomizer)                    | CSS      | Framework  | Interesting tool for CSS styling and files builds            |
| [Beer CSS](https://www.beercss.com)                                | CSS      | Framework  | -                                                            |
| [Bootstrap](https://getbootstrap.com)                              | CSS      | Framework  | -                                                            |
| [Bonsai](https://github.com/bonsaicss/bonsai.css)                  | CSS      | Framework  | Utility complete framework < 45kb                            |
| [Bulma](https://bulma.io)                                          | CSS      | Framework  | Useful for SvelteKit, until ecosystem matures                |
| [Halfmoon](https://www.gethalfmoon.com)                            | CSS      | Framework  | -                                                            |
| [Milligram](https://milligram.io)                                  | CSS      | Framework  | Minimalist CSS framework, only 2kb                           |
| [NES](https://nostalgic-css.github.io/NES.css)                     | CSS      | Framework  | Library for the look of a NES console                        |
| [PostCSS](https://postcss.org)                                     | CSS      | Framework  | CSS from JavaScript                                          |
| [Pico](https://github.com/picocss/pico)                            | CSS      | Framework  | Minimal CSS Framework for semantic HTML                      |
| [Spruce](https://github.com/conedevelopment/sprucecss)             | CSS      | Framework  | CSS design system built on Sass                              |
| [TailWind](https://tailwindcss.com)                                | CSS      | Framework  | The powerful web styling behemoth                            |
| [TUI CSS](https://github.com/vinibiavatti1/TuiCss)                 | CSS      | Framework  | Replicate Windows DOS UI                                     |
| [Uno CSS](https://unocss.dev)                                      | CSS      | Framework  | Consistent design with predefined styles                     |
| [Windows 7](https://khang-nd.github.io/7.css)                      | CSS      | Framework  | Replicate Windows 7 aesthetic                                |
| [XP CSS](https://botoxparty.github.io/XP.css)                      | CSS      | Framework  | Replicate Windows XP aesthetic                               |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Fyne](https://fyne.io)                                            | Go       | Desktop UI | -                                                            | 
| [Wails](https://github.com/wailsapp/wails)                         | Go       | Desktop UI | -                                                            |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Adonis JS](https://adonisjs.com)                                  | TS       | Node       | Laravel but for JS not PHP. Makes web apps and API servers   |
| [Elysia JS](https://elysiajs.com)                                  | TS       | Node       | TypeScript with End-to-End Type Safety, use with Bun         |
| [Express JS](https://github.com/expressjs/express)                 | JS       | Node       | Minimalist framework for Node JS                             |
| [Fastify](https://fastify.dev)                                     | JS       | Node       | low overhead web framework, for Node.js                      |
| [Hapi JS](https://hapi.dev)                                        | JS       | Node       | By Walmart. Focus on session management, security, testing   |
| [Koa JS](https://koajs.com)                                        | JS       | Node       | By Express team. Uses async functions to remove callbacks    | 
| [Loopback JS](https://loopback.io)                                 | TS       | Node       | TypeScript framework for building APIs and microservices     |
| [Meteor JS](https://www.meteor.com)                                | JS       | Node       | Full-stack JavaScript framework                              |
| [Nest JS](https://nestjs.com)                                      | JS       | Node       | Like Angular. For progressive enhanced, server-side apps     |
| [Sails JS](https://sailsjs.com)                                    | JS       | Node       | Popular MVC framework. Data API and SOA                      |
| [Socket.io](https://socket.io)                                     | JS       | Node       | Bidirectional low-latency communication                      |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Alpine JS](https://alpinejs.dev)                                  | JS       | Framework  | Lightweight, JavaScript framework                            |
| [Angular JS](https://v17.angular.io)                               | JS       | Framework  | TypeScript-based, focused single-page web applications       |
| [Astro JS](https://astro.build)                                    | JS       | Framework  | Focused on content-driven websites                           |
| [Aurelia JS](https://aurelia.io)                                   | JS       | Framework  | Straight forward JS framework                                |
| [Blueprint JS](https://blueprintjs.com)                            | JS       | Framework  | Flexible UI components                                       |
| [Data Star](https://data-star.dev)                                 | TS       | Framework  | 13.5kb lib for hypermedia systems. HTMX / Alpine alternative |
| [Ember JS](https://emberjs.com)                                    | JS       | Framework  | Framework that utilizes a component-service pattern          |
| [Gatsby](https://www.gatsbyjs.com)                                 | JS       | Framework  | Static site generator built on Node.js, React, GraphQL (OSS) |
| [Gestalt](https://gestalt.pinterest.systems)                       | JS       | Framework  | By Pintrest. Design system with a solid range of components  |
| [Gridsome](https://gridsome.org)                                   | JS       | Framework  | JAMstack framework for Vue.JS                                |
| [HTMX](https://htmx.org)                                           | JS       | Framework  | Very lightweight, dependency-free, no build process req.     | 
| [Hyperscript](https://hyperscript.org)                             | JS       | Framework  | Pairs with HTMX. Enhance with concise DOM, event, async      |
| [Hyperview](https://hyperview.org)                                 | JS       | Framework  | Hypermedia format, React Native client for server-side apps  |
| [Lit JS](https://lit.dev)                                          | JS       | Framework  | Built using the Web Component standard                       |
| [Mithril JS](https://mithril.js.org)                               | JS       | Framework  | 9kb client-side JS framework for Single Page Apps            |
| [Next JS](https://nextjs.org)                                      | JS       | Framework  | Opinionated framework focused on web apps                    |
| [Nuxt JS](https://nuxt.com)                                        | JS       | Framework  | Vue-linked alternative to Next JS                            |
| [Petite Vue](https://github.com/vuejs/petite-vue)                  | JS       | Framework  | 6kb subset of Vue, optimized for progressive enhancement     |
| [Preact](https://preactjs.com)                                     | JS       | Framework  | 3kB alternative to React                                     |
| [Redwood JS](https://redwoodjs.com)                                | JS       | Framework  | -                                                            |
| [React Redux](https://react-redux.js.org)                          | JS       | Framework  | State management library for React                           |
| [React Router](https://reactrouter.com/en/main)                    | JS       | Framework  | Routing library for React.Most popular                       |
| [Refine JS](https://refine.dev)                                    | JS       | Framework  | React meta-framework for CRUD-heavy web                      |
| [Remix JS](https://remix.run)                                      | JS       | Framework  | Full stack framework, focused on progressive enhancement     |
| [Solid JS](https://www.solidjs.com)                                | JS       | Framework  | Responsive, UI framework                                     |
| [SvelteKit](https://github.com/sveltejs/kit)                       | JS       | Framework  | Svelte JS refocused for the web                              |
| [Van JS](https://vanjs.org)                                        | JS       | Framework  | A 1.0kB reactive UI framework without React/JSX              |
| [Vue JS](https://vuejs.org)                                        | JS       | Framework  | A model–view–view model front end JS framework               |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Code Igniter](https://codeigniter.com)                            | PHP      | Framework  | -                                                            |
| [Laravel](https://laravel.com)                                     | PHP      | Framework  | -                                                            |
| [Sycamore](https://github.com/sycamore-rs/sycamore)                | Rust     | Framework  | Reactive library, create web apps in Rust and WebAssembly    |
| [Yii 2](https://www.yiiframework.com)                              | PHP      | Framework  | -                                                            |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Bits UI](https://www.bits-ui.com)                                 | JS CSS   | Primitives | A collection of headless component primitives                |
| [Headless UI](https://headlessui.com)                              | JS CSS   | Primitives | Suitable for Vue and Nuxt                                    |
| + [Svelte version](https://github.com/rgossiaux/svelte-headlessui) | JS CSS   | Primitives | Svelte aligned                                               |
| [Melt UI](https://melt-ui.com)                                     | JS CSS   | Primitives | Low-level builder API for headless components                |
| [Motion Primitives](https://motion-primitives.com)                 | JS CSS   | Primitives | -                                                            |
| [Porsche Design System](https://designsystem.porsche.com/v3)       | JS CSS   | Primitives | Complete JS framework and Component library                  |
| [Radix Primitives](https://github.com/radix-ui/primitives)         | JS CSS   | Primitives | Primitive library pack                                       |
| [Shoelace](https://shoelace.style)                                 | JS CSS   | Primitives | Forward-thinking library of web components and JS framework  |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [Aceternity](https://www.aceternity.com)                           | CSS HTML | Components | React, Next, Tailwind and Framer Motion. Copy-pastable       |
| [Animata](https://animata.design)                                  | CSS HTML | Components | -                                                            |
| [Ant Design](https://ant.design)                                   | CSS HTML | Components | By Alibaba. A top three most popular UI kit                  | 
| [Ant Design (Vue)](https://antdv.com)                              | CSS HTML | Components | Ant design library for Vue / Nuxt frameworks                 |
| [Atlas Kit](https://atlassian.design/components)                   | CSS HTML | Components | By Atlassian. Set of components (and primitives)             |
| [Base UI](https://mui.com/base-ui/getting-started/)                | CSS HTML | Components | Library of headless ("unstyled") React components            |
| [Blaze UI](https://www.blazeui.com)                                | CSS HTML | Components | -                                                            |
| [Blueprint UI](https://blueprintui.dev)                            | CSS HTML | Components | Flexible UI components                                       |
| [Catalyst](https://tailwindui.com/templates/catalyst)              | CSS HTML | Components | Components library pack, from makers of Tailwind UI          |
| [Chakra UI v2](https://v2.chakra-ui.com)                           | CSS HTML | Components | Modular, accessible library for React                        |
| [Copy UI](https://copyui.com)                                      | CSS HTML | Components | Extensive component library                                  |
| [Core UI](https://coreui.io)                                       | CSS HTML | Components | -                                                            |
| [Core UI (React)](https://coreui.io/react)                         | CSS HTML | Components | -                                                            |
| [Core UI (Vue)](https://coreui.io/vue)                             | CSS HTML | Components | -                                                            |
| [Glide Apps](https://grid.glideapps.com)                           | CSS HTML | Components | Component library for Tailwind CSS                           |
| [Daisy UI](https://daisyui.com/components)                         | CSS HTML | Components | 55 Tailwind CSS components, for the  Daisy UI library        |
| [David UI](https://www.david-ui-angular.com)                       | CSS HTML | Components | Business focused, Tailwind CSS and Angular library           |
| [Drab](https://drab.robino.dev)                                    | CSS HTML | Components | -                                                            |
| [Element Plus](https://element-plus.org)                           | CSS HTML | Components | 39 components, for Vue and Nuxt                              |
| [Evergreen](https://evergreen.segment.com)                         | CSS HTML | Components | -                                                            |
| [Fancyapps UI](https://fancyapps.com)                              | CSS HTML | Components | Library of JavaScript UI components                          |
| [Foundation](https://get.foundation)                               | CSS HTML | Components | UI framework with copy and paste ready components            |
| [Fomantic UI](https://fomantic-ui.com)                             | CSS HTML | Components | Fork of Semantic UI                                          |
| [Flowbite (React, Svelte)](https://flowbite.com/)                  | CSS HTML | Components | 600+ UI components                                           |
| [Flowbite (Vue, Nuxt)](https://flowbite-vue.com)                   | CSS HTML | Components | 600+ UI components. Suitable for Vue and Nuxt                |
| [Flowrift](https://flowrift.com/w/)                                | CSS HTML | Components | Tailwind UI Blocks                                           | 
| [Fresh](https://fresh.deno.dev)                                    | CSS HTML | Components | -                                                            |
| [Gestalt](https://gestalt.pinterest.systems/home)                  | CSS HTML | Components | -                                                            |
| [Grommet](https://v2.grommet.io)                                   | CSS HTML | Components | -                                                            |
| [Hover](https://www.hover.dev)                                     | CSS HTML | Components | Animated UI component set                                    |
| [Hono](https://hono.dev)                                           | CSS HTML | Components | -                                                            |
| [Hyper UI](https://www.hyperui.dev)                                | CSS HTML | Components | Open Source Tailwind CSS Components                          |
| [Joy UI](https://mui.com/joy-ui/getting-started)                   | CSS HTML | Components | -                                                            |
| [Kutty](https://kutty.netlify.app)                                 | CSS HTML | Components | By Netlify. Prebuilt Tailwind components                     |
| [Lukacho](https://ui.lukacho.com)                                  | CSS HTML | Components | -                                                            |
| [Magic UI](https://github.com/magicuidesign/magicui)               | CSS HTML | Components | -                                                            |
| [Mantine](https://mantine.dev)                                     | CSS HTML | Components | -                                                            |
| [Marko](https://markojs.com)                                       | CSS HTML | Components | Extends HTML for dynamic sites                               |
| [Material UI (React)](https://mui.com/material-ui)                 | CSS HTML | Components | UI lib implementing Google's Material Design (OSS)           |
| [Material Tailwind](https://www.material-tailwind.com)             | CSS HTML | Components | Tailwind CSS and 460+ React Components and 245+ Blocks       |
| [Materlialize](https://materializecss.com)                         | CSS HTML | Components | -                                                            |
| [Minimals](https://minimals.cc )                                   | CSS HTML | Components | -                                                            |
| [Myna UI](https://mynaui.com)                                      | CSS HTML | Components | -                                                            |
| [Naive (Vue)](https://www.naiveui.com/en-US/os-theme)              | CSS HTML | Components | A Vue JS component library                                   |
| [Neo-Brutalism](https://www.neobrutalism.dev)                      | CSS HTML | Components | A collection of neo-brutalism-styled Tailwind component      |
| [Next UI](https://nextui.org/)                                     | CSS HTML | Components | Styled, customizable UI components for Next JS               |
| [Nuxt UI](https://ui.nuxt.com)                                     | CSS HTML | Components | Collection of styled, customizable UI components             |
| [Onsen UI](https://github.com/OnsenUI/OnsenUI)                     | CSS HTML | Components | Mobile oriented web app development library                  |
| [Pagedone](https://pagedone.io)                                    | CSS HTML | Components | 1000+ UI components made with Tailwind CSS                   |
| [Park UI (React, Vue, Solid)](https://park-ui.com)                 | CSS HTML | Components | Built from Ark UI, uses Panda CSS instead of Tailwind.       |
| [Patternfly](https://www.patternfly.org)                           | CSS HTML | Components | - |
| [Pines UI](https://devdojo.com/pines)                              | CSS HTML | Components | Alpine JS and Tailwind CSS components                        |
| [Plain Admin](https://plainadmin.com)                              | CSS HTML | Components | Component library                                            |
| [Postsrc](https://postsrc.com/components)                          | CSS HTML | Components | Tailwind CSS components                                      |
| [Preline](https://preline.co)                                      | CSS HTML | Components | React, Vue, and HTML5 ready                                  |
| [Primer](https://primer.style)                                     | CSS HTML | Components | By GitHub                                                    |
| [Prime Faces](https://www.primefaces.org)                          | Java     | Components | JSF framework and components                                 |
| [Prime React](https://primereact.org)                              | CSS HTML | Components | React based feature-rich UI components                       |
| [Prime Vue](https://primevue.org)                                  | CSS HTML | Components | For Vue and Nuxt                                             |
| [Quasar](https://quasar.dev)                                       | CSS HTML | Components | -                                                            |
| [Radix](https://radix-ui.com)                                      | CSS HTML | Components | Component library optimized for fast development             |
| + [Radix-Vue](https://radix-vue.com)                               | CSS HTML | Components | Vue aligned component collection                             |
| [React-Admin](https://marmelab.com/react-admin)                    | CSS HTML | Components | React Framework for B2B Apps                                 |
| [React ARIA](https://react-spectrum.adobe.com/react-aria)          | CSS HTML | Components | ARIA aligned component collection                            |
| [React Spectrum](https://react-spectrum.adobe.com/react-spectrum)  | CSS HTML | Components | By Adobe.  Components are designed with accessibility        |
| [React Suite](https://rsuitejs.com)                                | CSS HTML | Components | -                                                            |
| [React Virtualised](https://bvaughn.github.io/react-virtualized)   | CSS HTML | Components | -                                                            |
| [Readymade UI](https://readymadeui.com)                            | CSS HTML | Components | Huge collection of 600+ pre-built Tailwind UI components     |
| [Rebass](https://github.com/rebassjs/rebass)                       | CSS HTML | Components | -                                                            |
| [Remix](https://remix.run/)                                        | CSS HTML | Components | Progressive enhancement and accessibility focused            |
| [Ripple UI](https://www.ripple-ui.com)                             | CSS HTML | Components | React and Tailwind CSS component library                     |
| [Sailboat](https://sailboatui.com)                                 | CSS HTML | Components | UI component library for Tailwind CSS                        |
| [Semantic UI](http://www.semantic-ui.com)                          | CSS HTML | Components | CSS components                                               |
| + [SemanticUI React](https://react.semantic-ui.com)                | CSS HTML | Components | Official React integration for Semantic UI                   |
| [Shadcn](https://ui.shadcn.com)                                    | CSS HTML | Components | Minimal styled component library                             |
| + [Shadcn (Vue)](https://shadcn-vue.com)                           | CSS HTML | Components | Unofficial port to Vue                                       |
| + [Shadcn (Svelte)](https://www.shadcn-svelte.com)                 | CSS HTML | Components | Unofficial port to Svelte                                    |
| [ShadCN Blocks](https://ui.shadcn.com/blocks)                      | CSS HTML | Components | Framework agnostic. Many templates, with multiple components |
| [Shuffle](https://shuffle.dev/components)                          | CSS HTML | Components | Huge no. of components. Tailwind, Bootstrap, MUI, & Bulma    |
| [Siemans Industrial Experience](https://ix.siemens.io)             | CSS HTML | Components | -                                                            |
| [SkeletonUI](https://www.skeleton.dev)                             | CSS HTML | Components | Decent, like DaisyUI                                         |
| [Styled Components](https://styled-components.com)                 | CSS HTML | Components | -                                                            |
| [Svelte Material UI](https://sveltematerialui.com)                 | CSS HTML | Components | Svelte Material UI components                                |
| [Svelte UX](https://svelte-ux.techniq.dev)                         | CSS HTML | Components | Collection of Svelte components                              |
| [Storefront UI](https://docs.storefrontui.io/v2/)                  | CSS HTML | Components | Tailwind components for Vue, React, and Qwik                 |
| [Syntax UI](https://syntaxui.com)                                  | CSS HTML | Components | Free UI components for RAD                                   |
| [Tachyons](https://tachyons.io)                                    | CSS HTML | Components | Older style component set, has a unique ezine style          |
| [Tailblocks](https://tailblocks.cc)                                | CSS HTML | Components | -                                                            |
| [Tailgrids](https://tailgrids.com)                                 | CSS HTML | Components | Tailwind CSS UI components                                   |
| [Tailkit](https://www.tailwind-kit.com)                            | CSS HTML | Components | Tailwind CSS UI components                                   |
| [Tailspark](https://tailspark.co)                                  | CSS HTML | Components | 350+ Tailwind CSS component library for React JS  and Vue JS |
| [Tailus](https://tailus.io/)                                       | CSS HTML | Components | Tailwind and HTML components                                 |
| [Tailwindtap](https://www.tailwindtap.com)                         | CSS HTML | Components | React and Tailwind components                                |
| [Tailwind Elements](https://tw-elements.com)                       | CSS HTML | Components | CtrlC/V'able, Bootstrap components recreated in Tailwind     |
| [Tailwind UI](https://tailwindui.com)                              | CSS HTML | Components | React and Vue ready, plus vanilla HTML/CSS                   |
| [Tailwind Widgets](https://tailwindwidgets.com)                    | CSS HTML | Components | Free (amongst some paid) components                          |
| [Theme UI](https://theme-ui.com)                                   | CSS HTML | Components | -                                                            |
| [TW Elements](https://tw-elements.com)                             | CSS HTML | Components | 500+ Tailwind UI kit                                         |
| [Tremor](https://www.tremor.so)                                    | CSS HTML | Components | Interesting set of components and blocks                     |
| [Unify UI](https://uno.unify-ui.dev)                               | CSS HTML | Components | Components use UnoCSS, Vue JS / Nuxt JS                      |
| [UI Ibelick](https://ui.ibelick.com)                               | CSS HTML | Components | Dark mode React and Tailwind components and effects          |
| [Vuetify](https://github.com/vuetifyjs/vuetify)                    | CSS HTML | Components | Vue focused library                                          |
| + [Vuetify Snips](https://snips.vuetifyjs.com)                     | CSS HTML | Components | Paid, UI collection built with Vuetify                       |
| [Vuestic](https://ui.vuestic.dev)                                  | CSS HTML | Components | -                                                            |
| [Vuesax](https://github.com/lusaxweb/vuesax)                       | CSS HTML | Components | -                                                            |
| [Wind Static](https://windstatic.com)                              | CSS HTML | Components | Elements & layouts using Tailwind CSS and Alpine.JS          |
| [Web3 Templates](https://web3templates.com)                        | CSS HTML | Components | -                                                            |
| [Wicked Blocks](https://wickedblocks.dev)                          | CSS HTML | Components | 120+ Tailwind responsive component and blocks                |
| [Wind Static](https://windstatic.com)                              | CSS HTML | Components | 197+ Alpine JS, Tailwind CSS elements, layouts, templates    |
| [Wind UI](https://wind-ui.com)                                     | CSS HTML | Components | Copy paste accessible for React and HTML                     |
| [Wired JS](https://wiredjs.com)                                    | CSS HTML | Components | Collection of custom elements that appear hand drawn         |
| :----------------------                                            |:-------- |:---------- |:----------------------                                       |
| [TailKits Components](https://tailkits.com/components)             | CSS HTML | Resource   | Collated lists of frontend UI elements, templates etc.       |
| [Tail Dashboards](https://taildashboards.com)                      | CSS HTML | Resource   | Fifteen free dashboards for Tailwind CSS and Alpine JS       |

### Desktop GUI Components

| SYSTEM NAME                                                                                  | GROUPING      | DESCRIPTION                                      |
| :------------------------------------------------------------------------------------------- |:------------- |------------------------------------------------- |
| [PY Window Styles](https://github.com/Akascape/py-window-styles)                             | Toolkit       | Standalone Windows theme selector element        |
| [Toolkit](https://github.com/Akascape/tkinter-toolkit)                                       | Toolkit       | Standalone toolkit app                           |
| [Theme Maker](https://github.com/Akascape/CTkThemeMaker)                                     | Toolkit       | Standalone CustomTKinter theme toolkit app       |
| :----------------------                                                                      |:------------- |------------------------------------------------- |
| [Animate](https://github.com/mrtnRitter/DearPyGui_Animate)                                   | DearPyGUI     | -                                                |
| [Theme Plugin Editor](https://github.com/awcook97/DearPyGui_EditThemePlugin)                 | DearPyGUI     | -                                                |
| [File Dialog](https://github.com/totallynotdrait/file_dialog)                                | DearPyGUI     | -                                                |
| [File Browser](https://github.com/fabriciochamon/DearPyGui_Extend#file-browser)              | DearPyGUI     | -                                                |
| [Markdown](https://github.com/IvanNazaruk/DearPyGui-Markdown)                                | DearPyGUI     | -                                                |
| [Wrap](https://github.com/DataExplorerUser/wrap)                                             | DearPyGUI     | -                                                |
| [Grid](https://github.com/Atlamillias/dearpygui-grid)                                        | DearPyGUI     | -                                                |
| ['Swiss Controls'](https://github.com/xrcyz/dpg-swisscontrols/tree/main)                     | DearPyGUI     | -                                                |
| [Autoscroll](https://github.com/DataExplorerUser/autoscroll)                                 | DearPyGUI     | -                                                |
| [Layout](https://github.com/fabriciochamon/DearPyGui_Extend#layout)                          | DearPyGUI     | -                                                |
| [Movable Groups](https://github.com/fabriciochamon/DearPyGui_Extend#movable-groups)          | DearPyGUI     | -                                                |
| [Cresliant](https://github.com/Cresliant/Cresliant)                                          | DearPyGUI     | -                                                |
| [Progress Bar](https://github.com/my1e5/dpg-examples/blob/main/threading/progress_bar.py)    | DearPyGUI     | -                                                |
| [Calculator](https://github.com/Lorg0n/im-calculator)                                        | DearPyGUI     | -                                                |
| [Drag and Drop](https://github.com/IvanNazaruk/DearPyGui-DragAndDrop)                        | DearPyGUI     | Windows only file drag and drop                  |
| [Draggable Node Editor](https://github.com/DataExplorerUser/drag_drop_node_editor)           | DearPyGUI     | drag and drop node                               |
| [Resource (i): DearPyGUI Examples](https://github.com/my1e5/dpg-examples)                    | DearPyGUI     | Collection of element examples                   |
| [Resource (ii): DearPyGUI Examples](https://github.com/yet-another-alex/dearpygui-examples)  | DearPyGUI     | Collection of element examples                   |
| :----------------------                                                                      |:------------- |------------------------------------------------- |
| [Colour picker](https://github.com/Akascape/CTkColorPicker)                                  | Customtkinter | Standard colour picker element                   |
| [Custom tooltips](https://github.com/Akascape/CTkToolTip)                                    | Customtkinter | Custom pointer icon element                      |
| [Dropdown menu](https://github.com/Akascape/CTkScrollableDropdown)                           | CustomTKinter | Drop down nav-style element                      |
| [Listbox](https://github.com/Akascape/CTkListbox)                                            | Customtkinter | Selection from list box element                  |
| [Menu bar ](https://github.com/Akascape/CTkMenuBar)                                          | Customtkinter | Drop in menu bar element                         |
| [Message box](https://github.com/Akascape/CTkMessagebox)                                     | Customtkinter | Display popup message box element                |
| [PDF viewer](https://github.com/Akascape/CTkPDFViewer)                                       | Customtkinter | Element to easily load and view PDF files        |
| [Pie chart](https://github.com/Akascape/CTkPieChart)                                         | Customtkinter | Pie chart element                                |
| [Radar chart](https://github.com/Akascape/CTkRadarChart)                                     | Customtkinter | Radar chart element                              |
| [Range selection](https://github.com/Akascape/CTkRangeSlider)                                | Customtkinter | Slider for ranges element                        |
| [Table](https://github.com/Akascape/CTkTable)                                                | Customtkinter | Data table element                               |
| [XY scrollable frame](https://github.com/Akascape/CTkXYFrame)                                | Customtkinter | Scrollable window frame                          |
| :----------------------                                                                      |:------------- |------------------------------------------------- |
| [Node system](https://github.com/Akascape/TkNodeSystem)                                      | TKinter       | <expand> element                                 |
| [Video player](https://github.com/Akascape/tkVideoPlayer)                                    | TKinter       | Drop in video player element, style how you wish |
| [Visualiser](https://github.com/Akascape/TkVisualizer)                                       | TKinter       | <expand> element                                 |
| :----------------------                                                                      |:------------- |------------------------------------------------- |
| [NodeGraphQt](https://github.com/jchanvfx/NodeGraphQt)                                       | QT            | -                                                |
| :----------------------                                                                      |:------------- |------------------------------------------------- |

### UI Libraries & Tools

| SYSTEM NAME                                                       | LANGUAGE  | DESCRIPTION                                                                      |
|:----------------------------------------------------------------- |:--------- |:-------------------------------------------------------------------------------- |
| [AG Grid](https://www.ag-grid.com/)                               | JS        | Advanced JS and CSS grid                                                         |
| [DocTOC](https://github.com/thlorenz/doctoc)                      | JS        | Auto-document TOC for Git Readme.md (GitLab/Hub, BitBucket, Ghost, Node)         |
| [Editor JS](https://editorjs.io)                                  | JS        | Block-style editor with a universal JSON output (OSS)                            |
| [MarkDoc](https://github.com/markdoc/markdoc)                     | JS        | Markdown-based authoring framework                                               |
| [Markdown It](https://github.com/markdown-it/markdown-it)         | JS        | Markdown parser                                                                  |
| [Monaco](https://github.com/microsoft/monaco-editor)              | JS        | By Microsoft. Code editor component                                              |
| [Next Auth JS](https://next-auth.js.org)                          | JS        | Authentication for Next.js                                                       |
| [Pragmatic](https://github.com/atlassian/pragmatic-drag-and-drop) | JS        | By Atlassian. A low level drag and drop toolchain UI library                     |
| [ReMark](https://github.com/remarkjs)                             | JS        | Markdown processor powered by plugins (OSS)                                      |
| [Sun Editor](https://github.com/JiHong88/SunEditor)               | JS        | WYSIWYG html editor, with no dependencies                                        |
| [Tiny MCE editor](https://github.com/tinymce/tinymce)             | JS        | #1 JS library for rich text editing. Available for React, Vue and Angular        |
| [TUI Editor](https://github.com/nhn/tui.editor)                   | JS        | Markdown WYSIWYG Editor                                                          |
| [Typograms](https://github.com/google/typograms)                  | JS        | By Google. Lightweight image format for simple diagrams in technical docs        |
| [UI Library Picker from Vercel](https://ui-libs.vercel.app/)      | JS CSS    | By Vercel. 'info cards' on various UI libraries                                  | 
| [Vue Drag and Drop](https://vue-fluid-dnd.netlify.app)            | JS        | Vue 3 library supporting drag and drop in many configurations                    |

### UI/Code Generators & App Scaffolding

| SYSTEM NAME                                                                    | DESCRIPTION                                                   |
| :----------------------------------------------------------------------------- | :------------------------------------------------------------ |
| [AnimaApp](https://www.animaapp.com)                                           | Figma to code platform, with AI                               |
| [CSS Grid](https://www.w3schools.com/css/css_grid.asp)                         | CSS grid based page layout                                    |
| [CSS3 Responsive Layout](https://codepen.io/kazzkiq/pen/pvqvxO)                | -                                                             |
| [DivJoy](https://divjoy.com)                                                   | React codebase generator                                      |
| [Docsify](https://docsify.js.org/)                                             | Markdown to HTML on-the-fly, good as documentation sites      |
| [Electron Vite](https://electron-vite.org)                                     | -                                                             |
| [GlideApps](https://grid.glideapps.com)                                        | React-ready editable data grid                                |
| [GSAP Starter Collection](https://stackblitz.com/@gsap-dev/collections)        | Webpage Interactivity starter kits for various UI frameworks  |
| [OpenUI](https://github.com/wandb/openui)                                      | Locally-hosted AI UI generator                                |
| [NextJS SAAS Starter](https://github.com/michaelshimeles/nextjs-starter-kit)   | Tailwind, Supabase, Prisma, Tanstack Query, Clerk, Shadcn etc |
| [Nuxtor](https://github.com/NicolaSpadari/nuxtor)                              | Desktop apps with Tauri, Nuxt 3 and UnoCSS                    |
| [Prompt2ui](https://github.com/sullyo/prompt2ui)                               | Locally-hosted AI UI generator                                |
| [PyHipster](https://pyhipster.github.io)                                       | -                                                             |
| [Scaffold Hub](https://www.scaffoldhub.io)                                     | Next JS generator, with Prisma, shadcn/UI, TailwindCSS        |
| [Tailwind CSS Grid](https://www.designtoolshub.com/tailwind-css/grid-generator)| CSS Grid tool                                                 |
| [Taxonomy](https://github.com/shadcn-ui/taxonomy)                              | A SAAS template by the maker of ShadCN                        |
| [TLDRaw](https://makereal.tldraw.com)                                          | Hand-drawn image to web UI                                    |
| [V0](https://v0.dev)                                                           | Created by Vercel. A React UI generator (limited free)        |
| [Wasp](https://wasp-lang.dev)                                                  | Full stack Rails-like framework for React, Node.js and Prisma |
| [Websim.ai](https://websim.ai)                                                 | 3rd party hosted AI-based UI generator                        |
| [Template: Astroship](https://web3templates.com/preview/astroship)             | Website Template: AstroJS, AlpineJS, Tailwind                 |
| [Yeoman](https://yeoman.io/generators)                                         | Library of scaffolding frameworks                             |

## Back-end

### Desktop (Cross-Platform Enabling)

| SYSTEM NAME                                    | DESCRIPTION                                                                   |
| :--------------------------------------------- | :---------------------------------------------------------------------------  |
| [Capacitor](https://capacitorjs.com)           | Native runtime for iOS, Android, and Progressive Web Apps                     | 
| [Electron](https://www.electronjs.org)         | The most popular tool (battle-tested), includes a lot of useful functionality |
| [Electron Build ](https://www.electron.build)  | Package, build an Electron app with “auto update” support                     |
| [Electron Forge](https://www.electronforge.io) | The second set of tools to build using the Electron framework                 |
| [Fyne](https://fyne.io)                        | Builds for the GO language                                                    |
| [Neutralino](https://neutralino.js.org)        | Builds as very small files, much smaller than electron                        |
| [Tauri](https://github.com/tauri-apps/tauri)   | Integrate any front-end framework that compiles to HTML/JS/ CSS               |
| [Wails](https://wails.io)                      | Build cross-platform desktop applications using Go                            |

### Libraries & Tools

| SYSTEM NAME                                                     | LANGUAGE | DESCRIPTION                                                                  |
|:--------------------------------------------------------------- |:-------- |:---------------------------------------------------------------------------- |
| [ArgParse](https://docs.python.org/3/library/argparse.html)     | Python   | Function supports coding CLI, handling help tasks etc.                       |
| [Asyncio](https://docs.python.org/3/library/asyncio.html)       | Python   | Library to write concurrent code using the async/await syntax.               |
| [Content Layer](https://contentlayer.dev)                       | JS       | SDK to convert markdown (so far) content into JSON                           |
| [Cropper JS](https://github.com/fengyuanchen/cropperjs)         | JS       | JavaScript image cropper. N.B. CSS has image processing functionality now    |
| [CSS Nano](https://github.com/cssnano/cssnano)                  | CSS      | CSS compression (minifier) tool                                              |
| [Diesel](https://diesel.rs/)                                    | Rust     | DB ORM, useful if using Tauri to create desktop apps                         |
| [FastSQL](https://github.com/fastai/fastsql)                    | Python   | By FastAPI. Library of extra usability for SQLAlchemy v2                     |
| [Go Fiber](https://github.com/gofiber/fiber)                    | Go       | Express inspired web framework written in Go                                 |
| [HTTP X](https://www.python-httpx.org)                          | Python   | HTTP client for sync and async APIs, supports HTTP/1.1 and HTTP/2            |
| [Ice Cream](https://github.com/gruns/icecream)                  | Python   | Improved logging messages, for enhanced clarity while debugging              |
| [Inline-CSS](https://github.com/jonkemp/inline-css)             | Python   | Convert applicable CSS from linked file to inline (emails)                   |
| [Lightning CSS](https://lightningcss.dev)                       | CSS      | CSS parser, transformer, bundler, and minifier                               |
| [MsgSpec](https://github.com/jcrist/msgspec)                    | Python   | Serialisation and validation library. Faster than Pydantic                   |
| [Mistune](https://github.com/lepture/mistune)                   | Python   | Python markdown parser                                                       |
| [PostCSS](https://github.com/postcss/postcss)                   | JS (CSS) | JS tools to manipulate CSS, linting, variables and mixins, transpiling       |
| [Prettier](https://github.com/prettier/prettier)                | Various  | Auto code formatting                                                         |
| [Pydantic](https://github.com/pydantic/pydantic)                | Python   | Data validation using Python type hints                                      |
| [PyMyPDF](https://pypi.org/project/PyMuPDF/)                    | Python   | PDF viewer                                                                   |
| [PyOxidizer](https://github.com/indygreg/PyOxidizer)            | Python   | Packing tool utility for producing binaries that embed Python                |
| [PyOxy](https://pyoxidizer.readthedocs.io/en/latest/pyoxy.html) | Python   | An alternative Python runner                                                 |
| [React Markdown](https://github.com/remarkjs/react-markdown)    | JS       | Markdown component for React                                                 |
| [React Redux](https://react-redux.js.org)                       | JS       | Bindings to allow UI to Redux Store interaction                              |
| [Redux](https://redux.js.org)                                   | JS       | Library to assist with global state management in React apps                 |
| [Reloadium](https://github.com/reloadware/reloadium)            | Python   | Python hot reloading and profiling                                           |
| [Requests](https://pypi.org/project/requests/)                  | Python   | HTTP requests library                                                        |
| [RS Build](https://github.com/web-infra-dev/rsbuild)            | JS       | A Rust (Rspack) based build tool                                             |
| [Ruff](https://github.com/astral-sh/ruff)                       | Python   | Fast linter and code formatter, replaces `PyLint` and `Black`                |
| [Rye](https://github.com/astral-sh/rye)                         | Python   | Project and package management, inc. `Ruff`, `UV`                            |
| [SQL Academy](https://www.sqlalchemy.org)                       | Python   | SQL Toolkit and Object Relational Mapper, persistence patterns for DB access |
| [SQL Model](https://github.com/tiangolo/sqlmodel)               | Python   | For interaction with SQL DBs, with Python objects                            |
| [Socket.io](https://socket.io)                                  | JS       | NodeJS. Event-driven library for real-time web applications                  |
| [Trio](https://github.com/python-trio/trio)                     | Python   | Library cover for async concurrency and I/O                                  |
| [UV](https://github.com/astral-sh/uv)                           | Python   | Package installer and resolver. Replaces `PIP`                               |
| [ZeroRPC](https://www.zerorpc.io)                               | Various  | Language-agnostic. For server-side internal messages e.g. link JS and Python |
| [Zustand](https://github.com/pmndrs/zustand)                    | JS       | Streamlined state management for React                                       |

## Miscellaneous

### Testing

| SYSTEM NAME                                                      | LANGUAGE | GROUPING       | DESCRIPTION                                                          |
|:---------------------------------------------------------------- |:-------- |:-------------- |:-------------------------------------------------------------------- |
| [Artillery](https://github.com/artilleryio/artillery)            | JS       | Performance    | Load testing platform                                                |
| [Allure](https://github.com/allure-framework)                    | VARIOUS  | Management     | Lightweight multi-language (inc. Python, JS) test reporting          |
| [Behave](https://github.com/behave/behave)                       | Python   | Infrastructure | Behaviour-Driven Development (BDD) dev tool, assists test creation   |
| [Browserless](https://browserless.io)                            | N/A      | Testing        | Cloud test automation                                                |
| [Bugasura](https://bugasura.io/)                                 | N/A      | Management     | AI-enabled bug reporting and issue tracking                          |
| [Chromatic](https://www.chromatic.com)                           | N/A      | Testing        | Visual testing & review tool for checking UI state                   |
| [Crosshair](https://github.com/pschanely/CrossHair)              | Python   | Testing        | - |
| [Concordion](https://concordion.org/index.html)                  | Java     | Infrastructure | Requirements into executable specifications                          |
| [Cucumber](https://cucumber.io/)                                 | Gerkin   | Infrastructure | Requirement collaboration for Behaviour-Driven Development (BDD)     |
| [Cypress](https://www.cypress.io/)                               | JS       | E2E            | Frontend test automation tool for regression                         |
| [DevPi](https://www.devpi.net/)                                  | Python   | Infrastructure | PyPi staging server, packaging, testing, release tool                |
| [Gatling](https://gatling.io)                                    | JS       | Performance    | Performance testing (OSS)                                            |
| [Gauge](https://gauge.org)                                       | JS Python| Testing        | By Thoughtworks. Works with Taiko.                                   |
| [Helium](https://github.com/mherrmann/helium)                    | Python   | Web App        | Lighter web automation with Python                                   |
| [HTTPIE](https://httpie.io)                                      | Python   | API            | A desktop API testing client, handles JSON.                          |
| + [HTTPIE](https://github.com/httpie/cli)                        | Python   | API            | Also available CLI for `http` requests                               |
| [Hypothesis](https://github.com/HypothesisWorks/hypothesis)      | Python   | Testing        | Property-based testing: tests parametrized by a source of examples   |
| [Jest](https://jestjs.io)                                        | JS       | Testing        | Testing Framework with a focus on simplicity (zero config)           |
| [K6](https://k6.io/open-source)                                  | JS       | Performance    | Load testing (OSS)                                                   |
| [Karma Runner](https://karma-runner.github.io/latest/index.html) | VARIOUS  | Testing        | By Angular. Test runner for a range of testing frameworks and tools  |
| [Katalon](https://katalon.com)                                   | VARIOUS  | Testing        | UI and API testing, CI runnable                                      |
| [LambdaTest](https://www.lambdatest.com)                         | VARIOUS  | Testing        | Cloud testing platform                                               |
| [Locust](https://locust.io)                                      | Python   | Performance    | Python load testing                                                  |
| [Mutmut](https://github.com/boxed/mutmut)                        | Python   | Testing        | Mutation testing framework                                           |
| [Nose2](https://nose2.io)                                        | Python   | Testing        | Improved Python `unittest`                                           |
| [Nox](https://nox.thea.codes/en/stable/)                         | Python   | Infrastructure | Virtual environment management and test CLI (see Tox)                |
| [Oxygen](https://oxygenhq.org)                                   | N/A      | Infrastructure | Assists setting up testing infrastructure Selenium & Appium          |
| [Playwright](https://playwright.dev)                             | VARIOUS  | Testing        | E2E / functional testing                                             |
| [Pre-Commit](https://github.com/pre-commit/pre-commit)           | Git      | Infrastructure | Framework for managing multi-language pre-commit hooks               |
| [Puppetry](https://puppetry.app)                                 | DSL      | Testing        | No code automation E2E                                               |
| [Puppeteer](https://pptr.dev/)                                   | JS       | Testing        | Node.js library high-level API control (Chrome/Firefox)              |
| [PyTest](https://docs.pytest.org/en/latest/)                     | Python   | Testing        | Python testing                                                       |
| + [Plugin List](https://docs.pytest.org/en/stable/reference/plugin_list.html) | Python | Testing | Plugins list available at pytest.org                             |
| ++ [PyTest-Env](https://pypi.org/project/pytest-env/)            | Python   | Testing        | Set Environment Variables in a `pytest.ini`/`pyproject.toml`         |
| ++ [PyTest-Freezeblaster](https://pypi.org/project/pytest-freezeblaster) | Python | Testing  | Wrap tests with fixtures in freeze_time                              |
| ++ [PyTest Mock](https://pypi.org/project/pytest-mock)           | Python   | Testing        | Mocker fixture wraps the `mock` package `patching API`               |
| [Reqable](https://reqable.com)                                   | N/A      | API            | Desktop API debugging and testing. Free community version            |
| [Visual Test](https://smartbear.com/product/visualtest)          | N/A      | Testing        | By SmartBear. Automated regression comparative testing               |
| [Sahi Pro](https://www.sahipro.com/)                             | N/A      | Testing        | No-code test automation tool                                         |
| [Sikuli](https://github.com/smysnk/sikuli-framework)             | Java     | Testing        | Adds object-oriented abstraction to Sikuli for testing  GUI elements |
| [Squash Test](https://www.squashtest.com)                        | N/A      | Management     | Self-hostable test management platform (OSS)                         |
| [Swagger](https://swagger.io)                                    | N/A      | API            | API testing tool by SmartBear                                        |
| [Taiko](https://taiko.dev/)                                      | JS       | Testing        | Node.js library for testing modern web applications (OSS)            |
| [Tox](https://tox.wiki/en/4.16.0/)                               | Python   | Infrastructure | Virtual env. management and test CLI (see Nox)                       |
| [Watir](http://watir.com/)                                       | Ruby     | Testing        | Browser test automation tool                                         |

### Documentation Platforms

| SYSTEM NAME                                                 | DESCRIPTION                                                                  |
| :---------------------------------------------------------- | :--------------------------------------------------------------------------- |
| [Confluence](https://www.atlassian.com/software/confluence) | Cloud hosted document storage and management. Free for < 10 users            |
| [Docsify](https://docsify.js.org)                           | Generates HTML documents from .md files on-the-fly                           | 
| [Docusaurus](https://docusaurus.io)                         | Uses MDX (markdown superset with JSX) to build HTML and React                |
| [Doxygen](https://www.doxygen.nl)                           | Automates the generation of documentation from source code comments (OSS)    |
| [Gitbook](https://www.gitbook.com)                          | Cloud hosted documentation. Free tier. OSS can apply for free offering       |
| [JSDoc 3](https://jsdoc.app)                                | JSDoc 3 is an API documentation generator for JavaScript                     |
| [MarkDoc](https://markdoc.dev)                              | Markdown-based syntax and toolchain for custom documentation sites           |
| [Mintlify](https://mintlify.com)                            | Customer facing documentation platform                                       |
| [MKDocs](https://www.mkdocs.org)                            | Static site generator for project documentation                              |
| [PDOC3](https://pdoc3.github.io/pdoc)                       | Auto-generate API documentation for Python projects                          |
| [PyDoc](https://docs.python.org/3/library/pydoc.html)       | Automatically generates documentation from Python modules                    |
| [Readthedocs](https://about.readthedocs.com)                | Cloud hosted project documentation. Free for OSS projects                    |
| [ReDoc](https://github.com/Redocly/redoc)                   | Generate API documentation from OpenAPI (formerly Swagger) definitions (OSS) |
| [Sphinx](https://www.sphinx-doc.org)                        | Generate from code, structured technical documents                           |

### Cloud IDEs, Environments as a Service (EAAS) (Containers & Cloud Systems)

| SYSTEM NAME                                            | DESCRIPTION                                                              |
| ------------------------------------------------------ | ------------------------------------------------------------------------ |
| [Codepen](https://codepen.io)                          | Developer front-end / portfolio / social media                           | 
| [Codesandbox](https://codesandbox.io)                  | Developer cloud IDE. 40 hours worth of VM credits per month              |
| [Coder](https://github.com/coder/coder)                | Remote development environments via Terraform                            |
| [Containers.dev](https://containers.dev)               | Repo for developer containers                                            |
| [Daytona](https://github.com/daytonaio/daytona)        | Self-host, create a devenv on any infrastructure, with a single command  |
| [Garden](https://garden.io)                            | Ephemeral Kubernetes environments for dev, test                          |
| [GitHub CodeSpaces](https://github.com/codespaces)     | Developer cloud IDE. 120 hr/pm free,                                     |
| [GitPod](https://www.gitpod.io)                        | 50 hr/month free, cloud-based developer envs                             |
| [IDX](https://idx.google.com)                          | By Google. Free cloud IDE                                                |
| [JetBrains Spaces](https://www.jetbrains.com/space)    | Manage remote development VMs                                            |
| [LocalStack](https://www.localstack.cloud)             | Host your own AWS stack, local-host instance for development             |
| [OpenStack](https://www.openstack.org/)                | Open source cloud operating system, IAAS                                 |
| [Qovery](https://www.qovery.com)                       | Internal developer platform for ephemeral dev / test environments        |
| [Repl.it](https://replit.com)                          | Cloud IDE. Free tier offers 10GB storage, 10GB transfer                  |
| [Squash Test Env](https://www.squash.io)               | Ephemeral test environments.                                             |
| [Stack Blitz](https://stackblitz.com)                  | Instant web dev environments, collaborative browser-based IDE            |
| [Svelte REPL](https://svelte.dev/)                     | Cheeky little online REPL for testing out Svelte ideas                   |
| [Test Containers](https://testcontainers.com)          | Open source framework for lightweight Docker instances for testing (OSS) |

### AI & LLM Development Libraries

| SYSTEM NAME                                                          | DESCRIPTION |
| -------------------------------------------------------------------- | :---------- |
| [Anthropic SDK)](https://github.com/anthropics/anthropic-sdk-python) | Python library for accessing Anthropic API |
| [Claudette](https://claudette.answer.ai)                             | Wrapper for Anthropic SDK, by Answer.ai. Adds useful utilities |
| [Faiss](https://github.com/facebookresearch/faiss)                   | Efficient similarity search and clustering of dense vectors |

### Standalone Technology

| SYSTEM NAME                                                                           | DESCRIPTION |
| :------------------------------------------------------------------------------------ | :---------- |
| [Alembic](https://github.com/sqlalchemy/alembic)                                      | By makers of SQLAlchemy. A database migrations tool. |
| [Baklava JS](https://github.com/newcat/baklavajs)                                     | Graph / node editor in the browser using VueJS |
| [Bun](https://github.com/oven-sh/bun)                                                 | Fast JavaScript runtime, bundler, test runner, and package manager |
| [CanvasUI](https://github.com/canvasui/CanvasUI)                                      | WebGL canvas for webpage UI |
| [CSS Grid Garden](https://cssgridgarden.com)                                          | Gamified CSS Grid practice |
| [DB Browser for SQLite (DB4S)](https://sqlitebrowser.org)                             | Desktop app for SQLite3 databases access and management |
| [Dendron](https://www.dendron.so)                                                     | Extension for note taking within VSCodium / VSCode |
| [Deno](https://github.com/denoland/deno)                                              | Runtime for JS, TypeScript, and WebAssembly; based on the V8 JS engine |
| [Dexie JS](https://dexie.org/)                                                        | A minimalistic wrapper for IndexedDB |
| [Flexbox Groggy](https://flexboxfroggy.com)                                           | Gamified CSS Flexbox practice |
| [Firefox Developer Edition](https://www.mozilla.org/en-GB/firefox/developer)          | Specialist font panel, unique CSS handling, JS debugger | 
| [Self-host Google Web Fonts Helper](https://gwfh.mranftl.com/fonts)                   | Creates `@font-face` to help self-host Google Fonts | 
| [Gradient Picker](https://davidjohnstone.net/lch-lab-colour-gradient-picker)          | Selection covers new colour spaces LAB and LCH (plus std: RGB, HSL, HSV) | 
| [Hypercolor](https://hypercolor.dev)                                                  | Gradient collection |
| [Jinja](https://jinja.palletsprojects.com/en/3.1.x/)                                  | Popular templating engine for Python |
| [LocalForage](https://github.com/localForage/localForage)                             | Offline storage. Wraps IndexedDB, WebSQL, or localStorage using a simple API |
| [Markdown Viewer](https://shd101wyy.github.io/markdown-preview-enhanced)              | A markdown visual design tool |
| [Modern Font Stacks](https://modernfontstacks.com)                                    | List of CSS typeface classification for every modern OS |
| [MS Default Devcontainer](https://hub.docker.com/r/microsoft/devcontainers-universal) | Range of languages installed, used by GitHUb Code Spaces as default option |
| [Nerd Fonts](https://www.nerdfonts.com/font-downloads)                                | Free fonts collection, good for bitmap-style terminals fonts |
| [Neumorphism CSS](https://neumorphism.io)                                             | Neumorphism element CSS generator |
| [Parcel](https://parceljs.org)                                                        | DX tool, zero configuration build system for JS |       
| [Profile 'Shield' Cards](https://github.com/0l1v3rr/github-readme-tech-stack)         | Create custom tech-stack cards |
| [Official Python Docker](https://hub.docker.com/_/python)                             | The official Python image available in Docker |
| [React Devtools](https://www.npmjs.com/package/react-devtools)                        | Assists investigation of React behaviour e.g states etc. |
| [Routify](https://routify.dev)                                                        | Advanced JS router: multiple Routers, multiple pages on a single layout |
| [Svelte REPL](https://svelte.dev/repl)                                                | Svelte sandbox correctly configured SvelteKit alternative available also |
| [Snipp.in](https://github.com/haxzie/snipp.in)                                        | Browser based note taking app, uses the Web API IndexedDB |
| [Snowpack](https://www.snowpack.dev)                                                  | fast frontend build tool for JS, supports many frameworks |
| [SVG Repo Tools](https://www.svgrepo.com/tools)                                       | List of tools related to SVG, and vector design |
| [Text Mage](https://github.com/Akascape/TEXTEMAGE)                                    | Desktop app to extract text from images using Tesseract |
| [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin) | TypeScript Vue Plugin (VS Code) |
| [VectorMaker](https://vectormaker.co/)                                                | Convert images into vector SVG |
| [Vite JS](https://vitejs.dev)                                                         | Fast build dev server, pre-bundles dependencies via esbuild |

***

## Note Todo

- [ ] [text](https://hakanalpay.com/bahunya/index.html)
- [ ] [text](https://andybrewer.github.io/mvp/)
- [ ] [text](https://purecss.io/)
- [ ] [text](https://cirrus-ui.netlify.app/)
- [ ] [text](https://watercss.kognise.dev/)
- [ ] [text](https://github.com/yegor256/tacit)
- [ ] [text](https://github.com/troxler/awesome-css-frameworks)
- [ ] 
- [ ] 
- [ ] [Example: Next JS & AI Chatbot Integration](https://tailkits.com/templates/nextjs-ai-chatbot)
- [ ] [Fastlite](https://answerdotai.github.io/fastlite/) - QoL improvements to _sqlite-utils_ 
- [ ] [FastWSGI](https://github.com/jamesroberts/fastwsgi)
- [ ] [React Spectrum](https://react-spectrum.adobe.com/react-spectrum/index.html)
- [ ] [Electron performance](https://www.electronjs.org/docs/latest/tutorial/performance)
- [ ] [Electron JS](https://www.electronjs.org/)
- [ ] [Uvicorn](https://www.uvicorn.org) | Python | ASGI server. Asynchronous, more suited for web sockets etc. |
- [ ] [Gunicorn](https://gunicorn.org) | Python | WSGI HTTP Server (for UNIX) |
- [ ] [Tornado](https://www.tornadoweb.org/en/stable) | Python | Web framework, async library, HTTP server |
- [X] ~~[Bun](https://github.com/oven-sh/bun/) JavaScript runtime, bundler, test runner, and package manager~~
- [X] ~~[Deno](https://deno.com/) | JS | A better, more secure JS Runtime alternative to NodeJS (++ dependency handling also)~~
- [ ] [Tauri](https://github.com/agmmnn/tauri-ui) - Electron alternative (makes desktop apps from JS sites), written in Rust

### Completed ToDo Items
- [x] ~~[Python Rio](https://rio.dev)~~
- [x] ~~[Snipp.in](https://github.com/haxzie/snipp.in)~~
- [x] ~~[MarkDoc](https://markdoc.dev/) - Markdown authoring framework~~ 
- [x] ~~[DivJoy](https://divjoy.com)~~
- [x] ~~[AnimaApp](https://www.animaapp.com)~~
- [x] ~~[GlideApps](https://grid.glideapps.com) - A React data grid~~
- [X] ~~[Fancyapps UI](https://github.com/fancyapps/ui) | Library of JavaScript UI components, includes the best lightbox - Fancybox5 |~~
- [X] ~~[Docsify](https://github.com/docsifyjs/docsify)~~
- [x] ~~[Taipy](https://taipy.io) - Web Application Development~~
- [x] ~~[WindUI](https://wind-ui.com)~~
- [x] ~~[Mesop](https://github.com/google/mesop)~~
- [x] ~~[Mistune]() Markdown parser with renderers and plugins~~
