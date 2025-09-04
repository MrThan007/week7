<template>
    <div :class="['sidebar', { 'sidebar-collapsed': collapsed }]">
        <div class="sidebar-header">
            <div class="logo">
                <i class="pi pi-home"></i>
                <span class="brand-name">TailAdmin</span>
            </div>
        </div>

        <div class="menu">
            <ul>
                <li>
                    <a href="#" class="menu-item active">
                        <i class="pi pi-chart-bar"></i>
                        <span class="menu-text">Dashboard</span>
                    </a>
                </li>
                <li>
                    <a href="Calendar" class="menu-item">
                        <i class="pi pi-calendar"></i>
                        <span class="menu-text">Calendar</span>
                    </a>
                </li>
                <li>
                    <a href="#" class="menu-item">
                        <i class="pi pi-user"></i>
                        <span class="menu-text">Profile</span>
                    </a>
                </li>
                <li class="menu-dropdown">
                    <button class="menu-toggle" @click="toggleMenu('task')">
                        <i class="pi pi-tasks"></i>
                        <span class="menu-text">Task</span>
                        <i class="pi" :class="isMenuOpen('task') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                    </button>
                    <ul v-if="isMenuOpen('task')" class="submenu">
                        <li><a href="#">To Do</a></li>
                        <li><a href="#">In Progress</a></li>
                        <li><a href="#">Completed</a></li>
                    </ul>
                </li>
                <li class="menu-dropdown">
                    <button class="menu-toggle" @click="toggleMenu('forms')">
                        <i class="pi pi-file"></i>
                        <span class="menu-text">Forms</span>
                        <i class="pi" :class="isMenuOpen('forms') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                    </button>
                    <ul v-if="isMenuOpen('forms')" class="submenu">
                        <li><a href="#">Basic Forms</a></li>
                        <li><a href="#">Advanced Forms</a></li>
                        <li><a href="#">Validation</a></li>
                    </ul>
                </li>
                <!-- Tables Menu -->
                <li class="menu-dropdown">
                    <button class="menu-toggle" @click="toggleMenu('tables')">
                        <i class="pi pi-table"></i>
                        <span class="menu-text">Tables</span>
                        <i class="pi" :class="isMenuOpen('tables') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                    </button>
                    <ul v-if="isMenuOpen('tables')" class="submenu">
                        <li><a href="#">Data Table</a></li>
                        <li><a href="#">Dynamic Table</a></li>
                        <li><a href="#">Editable Table</a></li>
                    </ul>
                </li>

                <!-- Pages Menu -->
                <li class="menu-dropdown">
                    <button class="menu-toggle" @click="toggleMenu('pages')">
                        <i class="pi pi-file"></i>
                        <span class="menu-text">Pages</span>
                        <i class="pi" :class="isMenuOpen('pages') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                    </button>
                    <ul v-if="isMenuOpen('pages')" class="submenu">
                        <li><a href="#">Login</a></li>
                        <li><a href="#">Register</a></li>
                        <li><a href="#">Forgot Password</a></li>
                    </ul>
                </li>
            </ul>

            <div class="support-section">
                <h4>SUPPORT</h4>
                <ul>
                    <li>
                        <a href="#" class="menu-item">
                            <i class="pi pi-envelope"></i>
                            <span class="menu-text">Messages</span>
                            <span class="badge">5</span>
                            <span class="pro-badge">Pro</span>
                        </a>
                    </li>
                    <li>
                        <a href="#" class="menu-item">
                            <i class="pi pi-inbox"></i>
                            <span class="menu-text">Inbox</span>
                            <span class="pro-badge">Pro</span>
                        </a>
                    </li>
                    <li>
                        <a href="#" class="menu-item">
                            <i class="pi pi-file-pdf"></i>
                            <span class="menu-text">Invoice</span>
                            <span class="pro-badge">Pro</span>
                        </a>
                    </li>
                </ul>
            </div>

            <div class="others-section">
                <h4>OTHERS</h4>
                <ul>
                    <!-- Charts Menu -->
                    <li class="menu-dropdown">
                        <button class="menu-toggle" @click="toggleMenu('charts')">
                            <i class="pi pi-chart-line"></i>
                            <span class="menu-text">Charts</span>
                            <i class="pi" :class="isMenuOpen('charts') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                        </button>
                        <ul v-if="isMenuOpen('charts')" class="submenu">
                            <li><a href="#">Line Chart</a></li>
                            <li><a href="#">Bar Chart</a></li>
                            <li><a href="#">Pie Chart</a></li>
                        </ul>
                    </li>

                    <!-- UI Elements Menu -->
                    <li class="menu-dropdown">
                        <button class="menu-toggle" @click="toggleMenu('ui')">
                            <i class="pi pi-palette"></i>
                            <span class="menu-text">UI Elements</span>
                            <i class="pi" :class="isMenuOpen('ui') ? 'pi-chevron-down' : 'pi-chevron-right'"></i>
                        </button>
                        <ul v-if="isMenuOpen('ui')" class="submenu">
                            <li><a href="#">Buttons</a></li>
                            <li><a href="#">Icons</a></li>
                            <li><a href="#">Inputs</a></li>
                        </ul>
                    </li>
                </ul>
            </div>
        </div>

        <div class="sidebar-footer">
            <a href="#" class="logout-link">
                <i class="pi pi-sign-out"></i>
                <span>Logout</span>
            </a>
        </div>
    </div>
</template>

<script>
export default {
    name: 'Sidebar',
    props: {
        collapsed: {
            type: Boolean,
            default: false
        }
    },
    emits: ['toggle-sidebar'],
    data() {
        return {
            menuStates: {
                task: false,
                forms: false,
                tables: false,
                pages: false,
                charts: false,
                ui: false
            }
        };
    },
    methods: {
        toggleMenu(menuName) {
            this.menuStates[menuName] = !this.menuStates[menuName];
        },
        isMenuOpen(menuName) {
            return this.menuStates[menuName];
        }
    }
};
</script>

<style scoped>
.sidebar {
    width: 250px;
    background: #1e293b;
    color: white;
    transition: all 0.3s ease;
    position: fixed;
    top: 0;
    left: 0;
    height: 100%;
    z-index: 1000;
    overflow-y: auto;
}

.sidebar-collapsed {
    width: 70px;
}

.sidebar-header {
    padding: 20px;
    text-align: center;
}

.logo {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
}

.brand-name {
    font-weight: bold;
    font-size: 1.2rem;
    margin-left: 10px;
}

.menu {
    padding: 20px 0;
}

.menu ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.menu-item {
    display: flex;
    align-items: center;
    padding: 12px 20px;
    text-decoration: none;
    color: white;
    border-radius: 8px;
    transition: background-color 0.3s ease;
    cursor: pointer;
}

.menu-item:hover {
    background-color: rgba(255, 255, 255, 0.1);
}

.menu-item.active {
    background-color: rgba(255, 255, 255, 0.15);
}

.menu-item i {
    margin-right: 10px;
    font-size: 1.2rem;
}

.menu-dropdown .menu-toggle {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background-color: rgba(40, 40, 62, 0.288);
    padding: 12px 20px;
    text-decoration: none;
    color: white;
    border-radius: 8px;
    transition: background-color 0.3s ease;
    cursor: pointer;
    width: 100%;
}

/* Indent submenu items */
.menu-dropdown .submenu a {
    display: block;
    padding: 8px 0 8px 20px;
    color: #cbd5e1;
    text-decoration: none;
    transition: color 0.3s ease;
}

.menu-dropdown .menu-toggle:hover {
    background-color: rgba(255, 255, 255, 0.1);
}

.menu-dropdown .menu-toggle i:last-child {
    margin-left: 10px;
    transition: transform 0.3s ease;
}

.menu-dropdown .menu-toggle.active i:last-child {
    transform: rotate(180deg);
}

.submenu {
    margin-top: 10px;
    padding-left: 20px;
}

.submenu li {
    margin: 5px 0;
}

.submenu li a {
    background-color: rgba(255, 255, 255, 0.1);
    border-radius: 10px;
}

.submenu a {
    color: #cbd5e1;
    text-decoration: none;
    padding: 8px 0;
    display: block;
}

.submenu a:hover {
    color: white;
}

.support-section,
.others-section {
    margin-top: 30px;
}

.support-section h4,
.others-section h4 {
    font-size: 0.8rem;
    color: #cbd5e1;
    margin-bottom: 10px;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.badge {
    background-color: #4ade80;
    color: white;
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 0.7rem;
    margin-left: 10px;
}

.pro-badge {
    background-color: #3b82f6;
    color: white;
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 0.7rem;
    margin-left: 10px;
}

.sidebar-footer {
    padding: 20px;
    text-align: center;
}

.logout-link {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    color: #cbd5e1;
    text-decoration: none;
    font-size: 0.9rem;
    padding: 10px 0;
    transition: color 0.3s ease;
}

.logout-link:hover {
    color: white;
}

/* Responsive styles */
@media (max-width: 768px) {
    .sidebar {
        width: 70px;
    }

    .sidebar-collapsed {
        width: 70px;
    }

    .logo {
        justify-content: center;
    }

    .brand-name {
        display: none;
    }

    .menu-item span.menu-text {
        display: none;
    }


    .menu-dropdown .menu-toggle span.menu-text {
        display: none;
    }

    .submenu {
        display: none;
    }

    .support-section h4,
    .others-section h4 {
        display: none;
    }

    .badge,
    .pro-badge {
        display: none;
    }

    .logout-link span {
        display: none;
    }

}
</style>