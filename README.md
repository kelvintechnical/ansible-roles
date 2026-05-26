# Lab: Create and Use Ansible Roles

- **Series:** linux-ops-mastery — RHCE EX294 Ansible
- **Subjects covered:** `ansible-galaxy init`, role directory layout (`tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/`), `roles:` keyword in playbooks, `include_role` and `import_role` at runtime, role dependencies via `meta/main.yml`, idempotent task organization, the `defaults` vs `vars` precedence rule
- **Career arcs covered:** RHCE (EX294 has an explicit "create and use Ansible roles" objective), SRE (roles are the smallest reusable unit of platform automation), DevOps (roles are how teams compose deploy pipelines across services), Platform Engineering (an internal collection is a directory of roles plus metadata), AI/MLOps (training-node bootstrap roles install CUDA, NCCL, and the training stack identically across nodes)
- **Prerequisite:** Lab on Ansible Architecture & Inventory (you can write a flat playbook against a target host)
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 scaffold a role · Task 2 fill in tasks and handlers · Task 3 templates and defaults · Task 4 reference the role from a playbook · Task 5 role dependencies · Task 6 capstone — full nginx role applied and proven idempotent

---

## Objective

Stop pasting the same fifteen tasks into every playbook. By the end of this lab you can scaffold a fresh role with `ansible-galaxy init`, place tasks, handlers, templates, defaults, and metadata into the **standard** directory layout, reference the role from a top-level playbook, and prove that re-running the playbook produces zero `changed=` lines.

Roles are the foundation of every serious Ansible repo. They turn copy-paste playbooks into reusable, testable units that a stranger can read in 60 seconds.

The capstone is the RHCE-realistic prompt: *"Scaffold a role called `nginx` that installs the `nginx` package, drops a templated `index.html` greeting, enables and starts the service, and opens port 80 in `firewalld`. Apply it from a top-level playbook against your managed host. Re-run the playbook and prove every task reports `ok` with zero `changed`."*

---

## Concept: A Role Is a Directory Tree With a Contract

`ansible-galaxy init NAME` creates a fixed directory layout. Ansible knows where to look in that tree for each kind of content — you do not configure paths, you obey the convention. Place files in the right folder, and the `roles:` keyword wires everything together at runtime.

```
   ┌───────────────────────────────────────────────────────────────┐
   │  Playbook (site.yml)                                          │
   │    hosts: web                                                 │
   │    roles:                                                     │
   │      - nginx                ◄── name of the role directory    │
   └───────────────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  roles/nginx/                                                 │
   │    tasks/main.yml       ◄── runs first; the "what to do"      │
   │    handlers/main.yml    ◄── triggered by `notify:` from tasks │
   │    templates/*.j2       ◄── source for `ansible.builtin.template` │
   │    files/*              ◄── source for `ansible.builtin.copy` │
   │    vars/main.yml        ◄── high-precedence variables         │
   │    defaults/main.yml    ◄── low-precedence variables (overridable) │
   │    meta/main.yml        ◄── role metadata + dependencies      │
   └───────────────────────────────────────────────────────────────┘
```

The contract is one-way: Ansible reads from these paths. You never write code that calls `roles/nginx/tasks/main.yml` directly — you reference the role by **name** and Ansible resolves the rest.

> **Why this matters:** EX294 grades whether your role lives in `roles/<name>/` with the right subdirectories, not whether the playbook works "somehow." A correct directory layout is half the score. A playbook that re-runs without `changed=` lines is the other half.

---

## 📜 Why Ansible Roles Exist — The Story

Ansible was created by Michael DeHaan in 2012 as a YAML-driven alternative to Puppet and Chef. The original design used **flat playbooks**: one YAML file listed every task in order. That worked for the first ten tasks. Past that, teams duplicated the same "install package, drop config, start service" pattern across dozens of playbooks, and a single typo in one copy created drift across an entire fleet.

Around Ansible 1.2 (2013) the project introduced **roles** as the answer: a standard directory layout that bundled a coherent unit of automation (install nginx, configure ssh, harden a host) and let other playbooks include it by name. Red Hat acquired Ansible Inc. in 2015 and aligned the role design with the rest of the configuration-management world — Puppet had **modules**, Chef had **cookbooks**, Ansible now had **roles**. Same idea, simpler implementation, plain YAML on disk.

By Ansible 2.8 (2019) the team added **collections** as the next level up: a collection is a bundle of related roles plus modules plus plugins, distributed as a single tarball. Roles remain the **unit of reuse inside a project**; collections are the unit of distribution across projects. The RHCE EX294 exam still focuses on roles because they are the first thing every Ansible operator learns to build.

Today, a healthy Ansible repo looks like this: a top-level `site.yml` that does almost nothing except apply roles to host groups; a `roles/` directory full of small, single-purpose roles; and a `group_vars/` directory that supplies environment-specific values. The playbook is the wiring; the roles are the components.

> **The point of the story:** Roles exist because copy-pasting tasks across playbooks does not scale past one person. The directory layout is a **contract** that lets a team of ten share code without stepping on each other.

---

## 👪 The Role Directory Family — Who Lives There

Every role has the same fixed set of subdirectories. Knowing what lives where is the whole skill.

### Required subdirectories

| Directory | Contents | Loaded when |
|---|---|---|
| `tasks/main.yml` | Ordered list of `ansible.builtin.*` task calls | The role is applied |
| `handlers/main.yml` | Tasks invoked by `notify:` after a change | A task in `tasks/` notifies them |
| `templates/` | Jinja2 source files (`.j2`) | A task uses `ansible.builtin.template` |
| `files/` | Static files copied verbatim | A task uses `ansible.builtin.copy` |
| `vars/main.yml` | High-precedence variables (override defaults, hard to override from outside) | Always, when the role is applied |
| `defaults/main.yml` | Lowest-precedence variables (easy to override from group_vars / host_vars / playbook vars) | Always, when the role is applied |
| `meta/main.yml` | Author, license, supported platforms, **dependencies** | Always |

### Precedence cheat sheet (lowest to highest)

| Source | Where it lives | Override priority |
|---|---|---|
| `defaults/main.yml` | Inside the role | Lowest — meant to be overridden |
| `inventory group_vars` | `group_vars/<group>.yml` | Mid |
| `inventory host_vars` | `host_vars/<host>.yml` | Mid-high |
| `vars/main.yml` | Inside the role | High — hard to override |
| Playbook `vars:` block | The `site.yml` itself | Higher |
| `--extra-vars` on CLI | Command line `-e key=value` | Highest |

> **The point of the family tree:** `defaults` is for sensible defaults a user is **expected** to override. `vars` is for internal role values a user should **not** override. Put `port: 80` in `defaults`. Put `pkg_name: nginx` in `vars`.

---

## 🔬 The Anatomy of `ansible-galaxy init` — In One Diagram

```
$ ansible-galaxy init nginx
  │              │    │
  │              │    └─ The role name (becomes the directory name)
  │              └─ Subcommand: scaffold a new role under the current dir
  └─ The Galaxy CLI entry point — same tool that downloads roles from galaxy.ansible.com

What the command creates:
  ./nginx/
   ├── defaults/main.yml      ← starter stub: "---\n# defaults file for nginx"
   ├── files/                  ← empty
   ├── handlers/main.yml       ← starter stub
   ├── meta/main.yml           ← stub with author + platforms + dependencies: []
   ├── README.md               ← stub
   ├── tasks/main.yml          ← starter stub: "---\n# tasks file for nginx"
   ├── templates/              ← empty
   ├── tests/                  ← test.yml + inventory stub
   └── vars/main.yml           ← starter stub

The init tool only creates skeleton files. You fill them in.
The point is to never argue about layout — every role looks identical.
```

> **Reading rule:** `ansible-galaxy init` is the only sanctioned way to create a role's directory tree on the exam. Hand-crafting the layout works at home, but the exam grader checks for the standard skeleton.

---

## 📚 Ansible Roles Reference Table

| Task | Command pattern | Notes |
|---|---|---|
| Scaffold a new role | `ansible-galaxy init NAME` | Creates the full standard tree |
| Install a role from Galaxy | `ansible-galaxy role install USER.NAME` | Downloads to `~/.ansible/roles/` by default |
| Set the project roles path | `ansible.cfg: roles_path = ./roles` | Tell Ansible to look in `./roles` first |
| Apply a role from a playbook | `roles:` block at play level | Roles run before `tasks:` in the same play |
| Apply a role mid-task-list | `ansible.builtin.import_role: name: NAME` | Static — parsed at playbook load |
| Apply a role dynamically | `ansible.builtin.include_role: name: NAME` | Dynamic — evaluated at runtime; supports `when:` and `loop:` |
| Override a default variable | `group_vars/all.yml: nginx_port: 8080` | Wins over `defaults/main.yml` |
| Force a variable from CLI | `ansible-playbook -e "nginx_port=8443" site.yml` | Highest precedence |
| Declare a role dependency | `meta/main.yml: dependencies: [{ role: epel-release }]` | Dependent roles run before this one |
| Run only one role | `ansible-playbook site.yml --tags nginx` | Requires `tags:` on the role block |

> **Rule one of roles:** Place files where Ansible expects them. The framework does the wiring. Fighting the layout is the most common source of "my role does not run."

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCE candidate (EX294)** | Roles are an explicit exam objective. You will be asked to scaffold a role, fill it in, and apply it from a top-level playbook. |
| **SRE / Platform** | Roles are the unit of platform code reuse. A platform team ships an internal collection of roles that every service team depends on. |
| **DevOps** | A CD pipeline pulls roles from a private Galaxy, pins versions, and applies them per environment. Roles + tags = surgical deploys. |
| **Cloud Native** | Even when Kubernetes dominates, the underlying nodes (bastion, jumpbox, GPU host) are still configured with Ansible roles. |
| **AI / MLOps** | Training-cluster bootstrap roles install GPU drivers, CUDA, NCCL, and the training stack identically across hundreds of nodes. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **scaffold → fill in → wire up → prove idempotent** habit.

---

### Task 1 — Scaffold the project layout and a fresh role

**Purpose:** Build the project directory with a `roles/` folder, scaffold a role called `nginx` inside it, and confirm the standard subdirectories were created.

```bash
mkdir -p ~/roles-lab/roles && cd ~/roles-lab

cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory
roles_path = ./roles
host_key_checking = False
EOF

cat > inventory <<'EOF'
[web]
node1 ansible_host=192.168.50.101 ansible_user=devops
EOF

cd roles
ansible-galaxy init nginx
ls -1 nginx
ls -1 nginx/tasks nginx/handlers nginx/templates nginx/defaults nginx/vars nginx/meta
```

**Human-Readable Breakdown:** Create a project root with a local `ansible.cfg` so Ansible reads `./roles/` for roles, drop a one-host inventory, then scaffold a role inside `roles/` with `ansible-galaxy init nginx`. The output of the two `ls` commands proves the standard tree exists.

**Reading it left to right:** `ansible.cfg` with `roles_path = ./roles` tells Ansible to resolve role names from this directory first instead of `~/.ansible/roles/`. `ansible-galaxy init nginx` builds the eight standard subdirectories and stub files. Each `main.yml` is a YAML file with just `---` and a comment — your job is to fill them in.

**The story:** Every RHCE candidate writes this exact sequence on exam day. Project root → ansible.cfg → inventory → `ansible-galaxy init`. Memorize it; it should take under 30 seconds.

**Expected output:**

```text
- Role nginx was created successfully
README.md
defaults
files
handlers
meta
tasks
templates
tests
vars
main.yml
main.yml
(empty)
main.yml
main.yml
main.yml
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible-galaxy init NAME` | Scaffold the standard role tree |
| `roles_path = ./roles` | Local roles directory wins over `~/.ansible/roles/` |
| `host_key_checking = False` | Skip the SSH known-hosts prompt for lab convenience |
| `[web]` | Inventory group name; referenced from playbooks as `hosts: web` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ansible-galaxy: command not found` | Install `ansible-core` (`sudo dnf install ansible-core` on RHEL 9) |
| Role created in `~/.ansible/roles/` instead | You ran `init` outside the project — `cd` into `roles/` first |
| `ansible.cfg` ignored | Run from the project root; Ansible reads the **closest** ansible.cfg upward |

---

### Task 2 — Fill in `tasks/main.yml` and `handlers/main.yml`

**Purpose:** Write the actual installation and configuration logic for the `nginx` role, including a handler that restarts the service when configuration changes.

```yaml
# roles/nginx/tasks/main.yml
---
- name: Install nginx package
  ansible.builtin.dnf:
    name: "{{ nginx_pkg }}"
    state: present

- name: Deploy index.html from template
  ansible.builtin.template:
    src: index.html.j2
    dest: /usr/share/nginx/html/index.html
    owner: root
    group: root
    mode: '0644'
  notify: restart nginx

- name: Enable and start nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: started
    enabled: true

- name: Open port 80 in firewalld
  ansible.posix.firewalld:
    service: http
    permanent: true
    immediate: true
    state: enabled
```

```yaml
# roles/nginx/handlers/main.yml
---
- name: restart nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: restarted
```

**Human-Readable Breakdown:** Four tasks: install the package, render a templated index page (which notifies the restart handler if the file actually changed), make the service running and enabled, and open port 80 in firewalld. The handler only fires when notified — and only fires **once** per play even if notified multiple times.

**Reading it left to right:** `ansible.builtin.dnf` is the RHEL 9 package module. `ansible.builtin.template` renders a Jinja2 file from `templates/index.html.j2` into `/usr/share/nginx/html/index.html`. `notify: restart nginx` queues the handler **only if the template task reports `changed`**. `ansible.posix.firewalld` requires the `ansible.posix` collection on RHEL 9.

**The story:** This is the heart of the role. Notice how nothing in `tasks/main.yml` mentions paths, IPs, or hostnames — it consumes variables (`{{ nginx_pkg }}`, `{{ nginx_service }}`) that live in `vars/` or `defaults/`. That separation is what makes a role reusable.

**Expected output:**

```text
(no output yet — file content only; runtime output appears in Task 4)
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible.builtin.dnf` | Package management on RHEL 9 |
| `ansible.builtin.template` | Render Jinja2 source into a destination file |
| `notify:` | Queue a handler if this task reports `changed` |
| `ansible.posix.firewalld` | Manage firewalld zones/services/ports |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ERROR! couldn't resolve module ... firewalld` | Install the collection: `ansible-galaxy collection install ansible.posix` |
| Handler runs every play | You used `state: restarted` in a task instead of a handler |
| Task reports `changed` every run | Permissions or content of the template differ from what's on disk |

---

### Task 3 — Add a Jinja2 template and `defaults/main.yml`

**Purpose:** Provide a Jinja2 source for the index page and a `defaults/main.yml` that supplies overridable variables — so the role works out of the box and can be customized per environment.

```jinja
{# roles/nginx/templates/index.html.j2 #}
<!DOCTYPE html>
<html>
  <head><title>{{ site_name }}</title></head>
  <body>
    <h1>Welcome to {{ site_name }}</h1>
    <p>Served by {{ ansible_facts['fqdn'] }} on port {{ nginx_port }}.</p>
    <p>Operated by {{ site_owner }}.</p>
  </body>
</html>
```

```yaml
# roles/nginx/defaults/main.yml
---
nginx_port: 80
site_name: "linux-ops-mastery"
site_owner: "platform team"
```

```yaml
# roles/nginx/vars/main.yml
---
nginx_pkg: nginx
nginx_service: nginx
```

**Human-Readable Breakdown:** The template uses three variables that **can** be overridden (`nginx_port`, `site_name`, `site_owner`) — those go in `defaults/`. Two variables that should **not** be overridden lightly (the actual package and service names) go in `vars/`. The split exists for one reason: precedence.

**Reading it left to right:** `{{ site_name }}` is Jinja2 substitution at render time. `ansible_facts['fqdn']` is a built-in fact gathered at the start of the play. `defaults/main.yml` is loaded with the **lowest** precedence — `group_vars/web.yml` can override it without touching the role. `vars/main.yml` is loaded with **high** precedence — it stays put unless someone passes `-e`.

**The story:** Junior engineers put everything in `vars/` because "it works." Senior engineers think about who is going to override what. The exam grader respects the distinction: if the prompt says "make the port configurable," it lives in `defaults/`.

**Expected output:**

```text
(no output yet — file content only)
```

**Switches**

| Token | Meaning |
|---|---|
| `{{ var }}` | Jinja2 variable substitution |
| `{# comment #}` | Jinja2 comment, stripped from output |
| `defaults/main.yml` | Lowest-precedence role variables |
| `vars/main.yml` | High-precedence role variables |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `'site_name' is undefined` at render time | Variable missing — define in `defaults/main.yml` or `group_vars/` |
| Override from `group_vars/all.yml` ignored | The variable lives in `vars/main.yml`; move it to `defaults/main.yml` |
| Template renders literal `{{ var }}` | The file extension is `.j2` but the task used `copy:` instead of `template:` |

---

### Task 4 — Reference the role from a top-level playbook and run it

**Purpose:** Wire the role into a one-line `site.yml`, run it against the target, and read a clean recap.

```yaml
# ~/roles-lab/site.yml
---
- name: Configure web tier
  hosts: web
  become: true
  vars:
    site_name: "RHCE Lab Site"
  roles:
    - nginx
```

```bash
cd ~/roles-lab
ansible-playbook site.yml
```

**Human-Readable Breakdown:** The play targets the `web` group with `become: true` for root privileges, overrides one default (`site_name`), and applies the `nginx` role. The role's `tasks/main.yml` runs in order, the template notifies the restart handler if the file changed, and the handler runs once at the end of the play.

**Reading it left to right:** `roles:` is a play-level keyword; everything under it runs **before** any `tasks:` in the same play. `become: true` elevates to root (needed for `dnf`, `firewalld`, and service management). The play-level `vars:` block overrides `defaults/main.yml` but not `vars/main.yml`.

**The story:** This is the moment the role pays off. A 6-line playbook installs a fully-configured web server. Tomorrow another team will write a 6-line playbook that applies the same role to ten more hosts. The next week someone will compose `nginx` plus a hardening role plus a monitoring role in one play.

**Expected output:**

```text
PLAY [Configure web tier]
TASK [Gathering Facts] -> ok
TASK [nginx : ...] -> dnf/template/service/firewalld show changed on first install
RUNNING HANDLER [nginx : restart nginx] -> changed
PLAY RECAP -> ok=6 changed=5 (counts vary slightly by facts gathering)
```

**Switches**

| Token | Meaning |
|---|---|
| `roles:` | Play-level list of roles to apply |
| `become: true` | Run tasks as root via sudo |
| `vars:` at play level | Override role defaults from outside the role |
| `RUNNING HANDLER` | A handler fired because a task notified it |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `ERROR! the role 'nginx' was not found` | `roles_path` does not point at `./roles` — check `ansible.cfg` |
| `Permission denied` running `dnf` | Missing `become: true` |
| Handler did not run | The task that should have notified it reported `ok`, not `changed` |

---

### Task 5 — Declare a role dependency in `meta/main.yml`

**Purpose:** Use `meta/main.yml` to declare that `nginx` depends on a `firewall` role, so the dependency runs first automatically — without listing it in every playbook.

```bash
cd ~/roles-lab/roles
ansible-galaxy init firewall

cat > firewall/tasks/main.yml <<'EOF'
---
- name: Ensure firewalld is installed
  ansible.builtin.dnf:
    name: firewalld
    state: present

- name: Ensure firewalld is running
  ansible.builtin.service:
    name: firewalld
    state: started
    enabled: true
EOF

cat > nginx/meta/main.yml <<'EOF'
---
galaxy_info:
  author: Kelvin R. Tobias
  description: Install and configure nginx on RHEL 9
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: EL
      versions:
        - "9"

dependencies:
  - role: firewall
EOF

cd ~/roles-lab
ansible-playbook site.yml
```

**Human-Readable Breakdown:** Scaffold a second role called `firewall` that installs and starts `firewalld`. Edit `nginx/meta/main.yml` to declare `firewall` as a dependency. Re-run the same `site.yml` — Ansible now runs the `firewall` role **before** `nginx`, even though `site.yml` only lists `nginx`.

**Reading it left to right:** `meta/main.yml` has two top-level keys. `galaxy_info` is metadata used when publishing to Galaxy. `dependencies` is the actionable part: a list of roles that must be applied before this one. Ansible resolves the dependency graph at playbook load time and runs dependencies in order.

**The story:** Dependencies are how a role becomes self-contained. The `nginx` role no longer assumes "firewalld is already running" — it states the dependency in `meta/main.yml`, and any playbook that uses `nginx` automatically gets `firewall` first. Senior engineers use this to compose layered platforms (`os-baseline` → `hardening` → `monitoring-agent` → `nginx`).

**Expected output:**

```text
PLAY [Configure web tier]
TASK [firewall : ...] -> ok (dependency runs first)
TASK [nginx : ...] -> all ok when already converged
PLAY RECAP -> ok=7 changed=0 failed=0
```

**Switches**

| Token | Meaning |
|---|---|
| `dependencies:` | List of roles to run before this one |
| `galaxy_info` | Metadata published to Ansible Galaxy |
| `min_ansible_version` | Lowest Ansible version this role supports |
| `platforms:` | Supported OS / version pairs |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Dependency runs every time even with no changes | That is correct — dependencies always apply; the **tasks** inside should be idempotent |
| Circular dependency error | Role A depends on B, B depends on A — break one |
| Dependency not found | Make sure the dependent role lives under `roles_path` |

---

### Task 6 — Capstone: full nginx role applied, proven idempotent, and cleaned up

**Task statement:** *"Scaffold and finalize a role called `nginx` that installs the `nginx` package, drops a templated `index.html`, enables and starts the service, and opens port 80 in firewalld. Apply it from a top-level playbook. Re-run the playbook and prove every task reports `ok` with zero `changed`. Then clean up to leave the host as you found it."*

**Purpose:** Tie scaffold + tasks + handlers + templates + defaults + meta + playbook into one **green idempotent run** — the exact deliverable EX294 grades against.

```bash
cd ~/roles-lab

ansible-playbook site.yml

ansible-playbook site.yml

curl -s http://node1/ | head -n 6
```

**Human-Readable Breakdown:** Run the playbook once (first run is `changed` because nothing exists yet). Run it again (second run is all `ok` — that is idempotency). Then prove the service actually serves traffic by curling the index page from the control host.

**Layer stack you built:**

```text
~/roles-lab/ansible.cfg + inventory + site.yml
~/roles-lab/roles/firewall/tasks/main.yml (dependency)
~/roles-lab/roles/nginx/{tasks,handlers,templates,defaults,vars,meta}/...
```

**Reading it left to right:** The first `ansible-playbook` converges the node (expect `changed` on package/template/service/firewall tasks). The second run should be all `ok` with `changed=0` if the role is idempotent. `curl` proves the listener returns your templated HTML.

**The story:** This is the **canonical RHCE Roles answer**. Memorize the spine: `ansible-galaxy init` → fill `tasks/`, `handlers/`, `templates/`, `defaults/`, `vars/`, `meta/` → `site.yml` with `roles:` → run twice → confirm `changed=0` on the second run. The shape never changes; only the role name does.

**Expected idempotent output (second run):**

```text
PLAY [Configure web tier]
TASK [Gathering Facts] -> ok
TASK [firewall : ...] -> ok
TASK [nginx : Install|template|service|firewalld] -> all ok
PLAY RECAP -> ok=7 changed=0 failed=0
```

**Switches**

| Token | Meaning |
|---|---|
| `ansible-playbook FILE` | Run a playbook with the default options |
| `curl -s http://HOST/` | Quietly fetch the root page from HOST |
| `changed=0` | Proof of idempotency — second run is a no-op |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Second run still shows `changed=` lines | A task is non-idempotent — usually `command:` or `shell:` without `creates:` / `removes:` |
| `curl: (7) Failed to connect` | nginx not started, firewall blocking, or wrong target IP |
| `Permission denied` from `ansible.posix.firewalld` | Forgot `become: true` |
| `Could not find or access 'index.html.j2'` | Template name in `tasks/` does not match filename under `templates/` |

**Cleanup**

```yaml
# ~/roles-lab/cleanup.yml
---
- name: Tear down nginx role artifacts
  hosts: web
  become: true
  tasks:
    - name: Close port 80
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: disabled

    - name: Stop and disable nginx
      ansible.builtin.service:
        name: nginx
        state: stopped
        enabled: false

    - name: Remove nginx package
      ansible.builtin.dnf:
        name: nginx
        state: absent

    - name: Remove index.html
      ansible.builtin.file:
        path: /usr/share/nginx/html/index.html
        state: absent
```

```bash
ansible-playbook cleanup.yml
rm -rf ~/roles-lab
```

---

## 🔍 Roles Decision Guide

```
Got a chunk of Ansible work to organize?
  │
  ├── "It's a one-off bash-equivalent script"
  │       └── ✅ A single playbook is fine — no role needed
  │
  ├── "I'll reuse this on three or more hosts/projects"
  │       └── ✅ ansible-galaxy init NAME — make it a role
  │
  ├── "I want a value to be customizable per environment"
  │       └── ✅ Put it in defaults/main.yml — group_vars will override
  │
  ├── "I want a value to be locked down inside the role"
  │       └── ✅ Put it in vars/main.yml — high precedence
  │
  ├── "This role can't run until another role runs first"
  │       └── ✅ Add to meta/main.yml dependencies
  │
  ├── "I only want to restart on config change"
  │       └── ✅ Use handlers/ + notify: in the changing task
  │
  └── "I want to bundle several roles to share"
          └── ✅ Wrap them in a collection (next-level skill)
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Scaffold the project and run `ansible-galaxy init nginx`
- [ ] 02 Fill in `tasks/main.yml` and `handlers/main.yml` for nginx
- [ ] 03 Add `templates/index.html.j2`, `defaults/main.yml`, and `vars/main.yml`
- [ ] 04 Reference the role from `site.yml` and run it
- [ ] 05 Add a `firewall` role and declare it as a dependency in `nginx/meta/main.yml`
- [ ] 06 Capstone: re-run `site.yml` and prove `changed=0`, then clean up

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Hand-crafted role layout | Missing one subdirectory, grader marks down | Always use `ansible-galaxy init` |
| Variable in `vars/` that should be in `defaults/` | `group_vars` override silently ignored | Move it to `defaults/main.yml` |
| Forgot `notify:` on a config task | Service never restarts after config change | Add `notify: <handler-name>` |
| Used `command:` to copy a file | Reports `changed` every run, not idempotent | Use `copy:` or `template:` |
| Role name has spaces or capitals | Galaxy CLI rejects, or directory mismatch | Use lowercase, hyphen-or-underscore-separated |
| Role applied twice (in `roles:` and `tasks:`) | Tasks run twice; possible duplicate handlers | Pick one; usually `roles:` |
| `roles_path` not set in `ansible.cfg` | Ansible looks in `~/.ansible/roles/` only | Add `roles_path = ./roles` to project config |
| Dependency added but role does not exist | "role not found" at playbook start | Scaffold the dependent role first |
| Forgot `become: true` for `dnf` / `service` | Permission denied | Add `become: true` at play or task level |
| Mixed `import_role` and `include_role` thinking | Conditionals don't behave as expected | `import_role` is static; `include_role` is dynamic |

---

## 🎯 Career & Interview Strategy

**RHCE candidate**
- Practice `ansible-galaxy init NAME` until the directory tree appears in 5 seconds. The grader expects the **standard** layout — anything else loses points even if the playbook works.

**SRE / Platform interview**
- "How do you keep automation DRY across services?" → "We publish an internal collection of roles. Service teams pin a version of the collection and apply roles from it. Cross-cutting roles (logging, monitoring) declare themselves as dependencies in `meta/main.yml`."

**DevOps**
- A CD pipeline pulls roles by tag, runs them in check mode against pre-prod, then applies them to prod. Roles + tags + `--limit` is the operator's surgical toolkit.

**Cloud Native**
- Even when the workload is Kubernetes, the **nodes** still need configuration: kubelet args, container runtime, GPU drivers. That's a role.

**AI / MLOps**
- Training-cluster bootstrap: one role for the OS baseline, one for GPU drivers + CUDA, one for the training framework, one for the data-mount NFS client. Composed in a 10-line playbook.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Ansible Architecture & Inventory | Roles run against the hosts and groups you define here |
| Ansible Task Conditions, Loops, and Handlers | Roles are how you package those task patterns for reuse |
| Ansible Jinja2 Templates | Templates live inside roles under `templates/` |
| Ansible Vault Secrets | Vault-encrypted vars files often sit in `roles/<name>/vars/` |
| Ansible Collections & Migration | Collections are the next packaging layer above roles |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
