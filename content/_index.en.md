---
title: "MySQL database scaling and optimization"
description: "Database consulting by Nicola Strappazzon: scaling, best practices, performance and cost optimization, migrations and safe use of AI. MySQL and ProxySQL specialist; experience with PostgreSQL, ClickHouse and Elasticsearch."

nav:
  - { label: "Services", href: "#servicios" }
  - { label: "Case studies", href: "#casos" }
  - { label: "About", href: "#sobre-mi" }
  - { label: "FAQ", href: "#faq" }
cta_short: "Contact"

hero:
  eyebrow: "Specialized database consulting"
  title: "Don't let your database be what holds your growth back."
  lead: "You take care of the business and the product; I take care of performance and scaling. I work side by side with your team on MySQL and ProxySQL, with best practices, data-driven diagnosis and costs right-sized to what you actually need. You always talk to the person doing the work."
  pillars: ["Scaling", "Best practices", "Optimization", "Right-sized costs"]
  primary: "Get a free assessment"
  secondary: "See services"
  note: "Reply within one business day."
  card:
    title: "Health report · MySQL 8.0"
    subtitle: "Sample findings from an audit"
    items:
      - { status: "bad",  text: "innodb_buffer_pool_size at 18% of RAM" }
      - { status: "bad",  text: "12 unindexed queries in the slow log top 20" }
      - { status: "warn", text: "Replica lag spikes of 340 s" }
      - { status: "warn", text: "ProxySQL without read/write split rules" }
      - { status: "ok",   text: "Daily backups verified by restore" }
    footer: "Every finding comes with impact, priority and fix."

clients:
  title: "Companies that have trusted DeBeAndo"

problems:
  eyebrow: "Sound familiar?"
  title: "Signs your database needs attention"
  items:
    - { title: "The app is slow and nobody knows why", text: "Queries that used to take milliseconds now take seconds, and it only happens at peak time." }
    - { title: "Every schema change is scary", text: "ALTER TABLE locks tables, requires maintenance windows or simply gets postponed." }
    - { title: "Growth catches you unprepared", text: "Traffic spikes that saturate the server, lagging replicas and an architecture that was never designed to scale." }
    - { title: "Backups nobody has restored", text: "Copies exist, but nobody knows how long recovery takes or whether it will work." }
    - { title: "Resources that don't match the load", text: "Instances get bigger instead of fixing the root cause, or you pay for capacity nobody uses." }
    - { title: "There's no DBA on the team", text: "Developers fight database fires instead of building product." }

services:
  eyebrow: "Services"
  title: "What I do for your database"
  lead: "Start with a well-defined project or have me on board continuously. You choose the level of involvement."
  items:
    - icon: "ha"
      title: "Scaling & architecture"
      text: "I get your database ready to grow: more traffic, more data and more teams, with no surprises or downtime."
      points:
        - "Scaling strategies: replicas, partitioning and sharding"
        - "Replication, failover and load balancing with ProxySQL"
        - "Capacity planning and high availability"
        - "Version upgrades and migrations to the cloud or between providers, without downtime"
        - "Infrastructure as code (Terraform, Ansible, Kubernetes)"
      ideal: "Best before growth, a launch or a change in scale."
    - icon: "speed"
      title: "Performance & cost optimization"
      text: "I remove bottlenecks and match resources to the real load: no more, no less."
      points:
        - "Slow query and execution plan analysis"
        - "Query rewriting and indexing"
        - "Memory, I/O and concurrency tuning"
        - "Instance and storage right-sizing"
        - "Before/after measurement of every change"
      ideal: "Best if you see slowness, timeouts or poorly sized resources."
    - icon: "audit"
      title: "Audit & best practices"
      text: "A complete review of your data platform against best practices, so you know where you stand and what your risks are."
      points:
        - "Server and engine configuration"
        - "Data model, indexes and data types"
        - "Security, users and privileges, and support for compliance audits (SOC 2)"
        - "Backups, replication and disaster recovery"
        - "Prioritized report with action plan"
      ideal: "Best as a first step or to get things in order before growing."
    - icon: "support"
      title: "Remote DBA"
      text: "A senior DBA for your project, without the cost of a full-time hire."
      points:
        - "Monitoring and alerting (Grafana, Prometheus)"
        - "Maintenance and upgrades"
        - "Review of migrations and schema changes"
        - "Incident response with agreed response times"
        - "Flexible monthly hours"
      ideal: "Best for teams without an in-house DBA."

ai:
  eyebrow: "Artificial intelligence"
  title: "AI applied to your databases, with judgment"
  lead: "AI speeds up development and operations, but without oversight it can ship problems to production that are hard to spot. I help you make the most of it without putting your data at risk."
  items:
    - icon: "code"
      title: "Review of AI-generated code"
      text: "Copilot, Cursor or Claude write schemas, queries and migrations that work in development but don't always hold up in production. I review them before they ship."
      points:
        - "Schemas, indexes and data types"
        - "Queries and execution plans"
        - "Safe migrations on large tables"
    - icon: "spark"
      title: "AI-assisted diagnosis"
      text: "I use my own AI-powered tools to analyze metrics, logs and queries much faster. I review and validate every conclusion myself."
      points:
        - "Slow log and metrics analysis"
        - "Pattern and anomaly detection"
        - "Always with human review"
    - icon: "shield"
      title: "Safely connected AI agents"
      text: "If your teams or products connect AI agents to the database (for example, through MCP), I design secure, limited and auditable access."
      points:
        - "Read-only users and least privilege"
        - "Dedicated replicas and load limits"
        - "Auditing of what each agent queries"

tech:
  eyebrow: "Technologies"
  title: "MySQL and ProxySQL specialist"
  lead: "This is my core and where I go deepest. I also have production experience with other databases that often sit alongside them."
  also_title: "Also experienced with"
  items:
    - { name: "MySQL", detail: "Percona Server, MariaDB, Amazon RDS and Aurora", featured: true }
    - { name: "ProxySQL", detail: "Load balancing, read/write routing, failover and query caching", featured: true }
    - { name: "PostgreSQL", detail: "Performance, replication and Amazon RDS" }
    - { name: "ClickHouse", detail: "Real-time analytics and data modeling" }
    - { name: "Elasticsearch", detail: "Search, indexing and cluster sizing" }
  infra_title: "Wherever your infrastructure lives"
  infra:
    - { name: "Amazon Web Services", detail: "RDS, Aurora and EC2" }
    - { name: "Microsoft Azure", detail: "Managed databases and virtual machines" }
    - { name: "Dedicated servers", detail: "Bare metal and private cloud in Europe" }
    - { name: "Kubernetes", detail: "Operators and Helm deployments" }

hood:
  eyebrow: "Under the hood"
  title: "I know the low-level tricks"
  lead: "From the query optimizer to the kernel's I/O scheduler: performance is won in the details almost nobody looks at. I do."
  terminal_title: "A few things I check"
  lines:
    - { p: "mysql>", c: "EXPLAIN ANALYZE SELECT …;", n: "real timings per plan node, not estimates" }
    - { p: "mysql>", c: "SHOW ENGINE INNODB STATUS\\G", n: "history list length, mutex contention, page splits" }
    - { p: "mysql>", c: "SELECT * FROM sys.schema_unused_indexes;", n: "indexes that only cost you writes" }
    - { p: "proxysql>", c: "SELECT * FROM stats_mysql_query_digest ORDER BY sum_time DESC LIMIT 10;", n: "the 10 most time-consuming queries" }
    - { p: "$", c: "cat /sys/kernel/mm/transparent_hugepage/enabled", n: "THP disabled to avoid latency spikes" }
    - { p: "$", c: "sysctl vm.swappiness", n: "keep the kernel from swapping out the buffer pool" }
    - { p: "$", c: "numactl --hardware", n: "interleaved memory on NUMA servers" }
  areas:
    - { title: "Engine & InnoDB", text: "Buffer pool, redo log, change buffer, flushing and checkpoints tuned to your workload." }
    - { title: "Optimizer", text: "Execution plans, histograms, covering indexes and hints when they're needed." }
    - { title: "Operating system", text: "I/O scheduler, filesystem, NUMA, huge pages and kernel limits." }
    - { title: "ProxySQL", text: "Query rules, multiplexing, connection pooling and read/write routing." }

cases:
  eyebrow: "Case studies"
  title: "Measurable results"
  lead: "Projects I have led or been part of throughout my career. For confidentiality, I don't name the company behind each case."
  challenge_label: "Challenge"
  solution_label: "What I did"
  items:
    - metric: "10×"
      label: "faster"
      sector: "Global education platform"
      challenge: "A critical service handling thousands of requests per second degraded with every traffic peak."
      solution: "I pinpointed the database bottleneck and led the refactoring. A safe server upgrade also cut costs by 25%."
    - metric: "−95%"
      label: "data costs"
      sector: "Real-time analytics SaaS"
      challenge: "Expensive, hard-to-run data infrastructure handling millions of events per second, with nightly jobs piling up delays."
      solution: "I modernized the infrastructure iteratively, without stopping the service. Nightly processing delays dropped by 99%."
    - metric: "−50%"
      label: "infrastructure costs"
      sector: "Digital content distribution"
      challenge: "Databases on in-house servers, costly to maintain and with no visibility into what was going on."
      solution: "I migrated the database to the cloud and built an observability system. Maintenance effort dropped by 30%."

oss:
  eyebrow: "Open source"
  title: "My own tools, open and auditable"
  lead: "When a problem keeps coming back, I turn it into a tool. They are all open source: you and your team can review every line before running them on your servers."
  more: "See them all on GitHub"
  items:
    - { name: "mysql-chunker", url: "https://github.com/debeando/mysql-chunker", text: "Updates or deletes large volumes of data in batches, pausing between them, without locking the table or causing replica lag." }
    - { name: "skeely", url: "https://github.com/debeando/skeely", text: "Schema linter for MySQL: spots common data-model mistakes while reviewing migrations, before they reach production." }
    - { name: "conduit", url: "https://github.com/nicola-strappazzon/conduit", text: "Access private databases through AWS SSM or Azure Bastion tunnels, with no public SSH ports or keys to manage." }
    - { name: "dacfy", url: "https://github.com/nicola-strappazzon/dacfy", text: "Data as Code for ClickHouse: databases, tables and materialized views, with populate and backfill, defined in YAML and deployed in one step." }
    - { name: "agent-mysql · agent-proxysql", url: "https://github.com/debeando/agent-mysql", text: "Lightweight agents that collect MySQL, ProxySQL and Amazon RDS metrics, ready for Kubernetes." }
    - { name: "mysql2parquet", url: "https://github.com/debeando/mysql2parquet", text: "Exports MySQL data to Parquet files for analytics and data lakes." }

process:
  eyebrow: "How I work"
  title: "A clear process, from start to finish"
  steps:
    - { title: "Intro call", text: "A free 30-minute call to understand your system, your problems and your goals." }
    - { title: "Diagnosis", text: "I analyze real metrics, configuration and queries. No guesswork: everything is backed by data." }
    - { title: "Plan & execution", text: "I propose changes prioritized by impact and risk, and apply them safely together with you." }
    - { title: "Follow-up", text: "I measure results, document everything and leave your team with the knowledge it needs." }

about:
  eyebrow: "Who's behind it"
  title: "Hi, I'm Nicola Strappazzon"
  role: "Data Systems Architect · Founder of DeBeAndo"
  photo_alt: "Photo of Nicola Strappazzon"
  paragraphs:
    - "I've spent over 15 years working with databases. I hold a degree in Computer Science and have worked as a DBA, Database Reliability Engineer and data tech lead at companies with heavy traffic and large data volumes, both in the cloud and on dedicated servers."
    - "DeBeAndo is me: no sales people, no juniors, no middlemen. The person who analyzes your database is the one who proposes the changes and applies them with you."
    - "I've been writing about databases since 2010 and, when I'm not working with MySQL, I'm probably coding in Go."
  facts:
    - "Barcelona · remote work"
    - "English, Spanish and Italian"
    - "MySQL, ProxySQL, AWS and Go"
  links:
    - { label: "LinkedIn", key: "linkedin" }
    - { label: "GitHub", key: "github_personal" }
    - { label: "Personal website", key: "website_personal" }
    - { label: "X", key: "x" }
    - { label: "Articles (Spanish)", href: "/blog/" }

why:
  eyebrow: "Why DeBeAndo"
  title: "Specialist, not generalist"
  lead: "I apply proven best practices and solutions I have already seen work in production, at companies processing millions of requests."
  items:
    - { title: "Real production experience", text: "High-traffic systems and large data volumes, in the cloud and on dedicated servers." }
    - { title: "Changes without stopping business", text: "I favor online operations and a rollback plan for every intervention." }
    - { title: "No lock-in", text: "I document and explain every change. Your team understands its database and doesn't depend on me." }
    - { title: "Confidentiality", text: "Minimal, auditable access and an NDA whenever you need one." }
    - { title: "Teamwork", text: "I plug into your Slack, your repositories and your way of working, as part of the team. In English, Spanish or Italian." }
    - { title: "Flexibility", text: "Fixed project, block of hours or ongoing support: I adjust my involvement to what you need at each stage." }

faq:
  eyebrow: "FAQ"
  title: "Common questions"
  items:
    - { q: "How much does it cost?", a: "It depends on scope, and we agree on it in the first meeting, as soon as I understand what you need. Rates are competitive: with no consultancy overhead or middlemen, you only pay for the technical work. Audits and defined projects are fixed-price, and the remote DBA service works with a monthly block of hours." }
    - { q: "Do you work alone? What if you're unavailable?", a: "Yes, DeBeAndo is a one-person consultancy, which means you always talk to the person doing the work. So you don't depend on me, everything is documented in your repositories and your team knows about every change. Absences are announced in advance and support coverage is agreed in the contract." }
    - { q: "What is your availability?", a: "I work on a project basis, outside regular office hours. Scope, deadlines and working windows are agreed from the start, and meetings with your team are scheduled in advance. That is why I don't offer 24/7 on-call: if you need incident support, we agree on it in the contract with realistic response times." }
    - { q: "Do you need access to our servers? How do you handle it?", a: "Yes, but always through channels you control: security comes first. Usually you give me access to a company laptop or virtual desktop, with your corporate sign-in (SSO and MFA), from which I reach the database through AWS Systems Manager (SSM), Azure Bastion or your VPN. No open ports or shared passwords: a named user with read and write permissions for the audit and the work itself (or read-only for an initial analysis), that your team can audit and revoke at any time. If your policy requires it, I can also work only from metrics, logs and output your team shares with me." }
    - { q: "Where can our database be hosted?", a: "Anywhere: Amazon Web Services (RDS, Aurora, EC2), Microsoft Azure, dedicated servers or your own data center, with or without Kubernetes." }
    - { q: "Which databases do you support?", a: "My core is MySQL (including Percona Server, MariaDB, RDS and Aurora) together with ProxySQL. I also have production experience with PostgreSQL, ClickHouse and Elasticsearch." }
    - { q: "Do you handle emergencies and incidents?", a: "Yes, but only under a support contract signed in advance, with response times and availability agreed beforehand. That way I know your system before something breaks and can respond reliably. I don't handle emergencies without a prior contract." }
    - { q: "Do you use AI with our company's data?", a: "Only if you authorize it and under the conditions we agree on. Most often, companies give me access to their own corporate AI tools, for example their Claude business account: that way the data stays within their contracts and privacy policies, not in outside accounts. I work with metrics, logs and structures whenever possible, never send sensitive data to external services without your permission, and I review every conclusion myself." }
    - { q: "Can you help us optimize infrastructure costs?", a: "Yes. I review queries, indexes, configuration and sizing so your infrastructure matches the real load. Depending on the case, that means saving money or investing it better to grow without surprises." }

contact:
  title: "Let's talk about your database"
  text: "Tell me what's going on: which database you use, where it's hosted and what problem you want to solve. I'll reply with the next steps."
  button: "Email me"
  subject: "Database consulting enquiry"

footer:
  tagline: "Specialized database consulting."
  rights: "All rights reserved."
---
