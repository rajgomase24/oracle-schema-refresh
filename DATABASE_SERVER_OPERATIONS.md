# Database Server-Based Operations Guide

## Overview

This Oracle Schema Refresh role is designed to run ALL Oracle operations directly on the database servers, not on the Ansible control node. This approach provides several advantages:

## Benefits of Server-Based Operations

### 1. **No Oracle Client Required on Control Node**
- Ansible control node only needs SSH access to database servers
- All Oracle tools (sqlplus, expdp, impdp) run natively on database servers
- Eliminates version compatibility issues between control node and database

### 2. **Performance Advantages**
- Local file operations (dump files created/read locally)
- No network transfer overhead for Oracle tools
- Better I/O performance with local disk access
- Reduced network latency for database operations

### 3. **Security Benefits**
- Database credentials stay on database servers
- Reduced attack surface (no Oracle clients on control node)
- Better isolation of database operations
- Simplified credential management

### 4. **Operational Simplicity**
- Standard Oracle DBA tools and paths
- Familiar environment for database administrators
- Easier troubleshooting with local Oracle tools
- Standard Oracle environment variables

## Architecture

```
┌─────────────────┐    SSH/WinRM    ┌─────────────────┐
│ Ansible Control│─────────────────▶│  Source DB      │
│ Node            │                 │  Server         │
│                 │                 │                 │
│ - Playbooks     │                 │ - Oracle Home   │
│ - Inventory     │                 │ - sqlplus       │
│ - Variables     │                 │ - expdp         │
│ - Templates     │                 │ - Dump files    │
└─────────────────┘                 └─────────────────┘
         │                                   │
         │          SSH/WinRM                │
         └───────────────────────────────────┼──────────┐
                                             │          │
                               ┌─────────────▼─────┐    │ rsync/scp
                               │  Target DB        │    │ (cross-DB only)
                               │  Server           │    │
                               │                   │    │
                               │ - Oracle Home     │◀───┘
                               │ - sqlplus         │
                               │ - impdp           │
                               │ - Dump files      │
                               └───────────────────┘
```

## Configuration Requirements

### 1. **Inventory Setup**
Configure your inventory to include Oracle database servers:

```ini
[oracle_source]
prod-db-01 ansible_host=192.168.1.10 ansible_user=oracle

[oracle_target]  
test-db-01 ansible_host=192.168.1.20 ansible_user=oracle

[oracle_all:children]
oracle_source
oracle_target

[oracle_all:vars]
ansible_become=yes
ansible_become_user=oracle
oracle_home=/u01/app/oracle/product/19.0.0/dbhome_1
```

### 2. **SSH Access Requirements**
- SSH key-based authentication to database servers
- Oracle user access or sudo privileges to Oracle user
- Proper file permissions for Oracle directories

### 3. **Same Database Configuration**
For same-database refresh (atomic operations):
```ini
[oracle_source]
prod-db-01 ansible_host=192.168.1.10

[oracle_target]
prod-db-01 ansible_host=192.168.1.10  # Same server
```

## Connection Methods

### 1. **Local Database Connections**
All database connections use local connection strings:
```yaml
# Instead of: user/pass@host:port/service
# Uses: user/pass@service (local connection)
db_connections:
  source_local: "system/password@PROD"
  target_local: "system/password@TEST"
```

### 2. **Oracle Environment Variables**
Set on database servers:
```bash
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=PROD
export PATH=$ORACLE_HOME/bin:$PATH
```

## File Operations

### 1. **Dump File Management**
- Export dump files created locally on source server
- Import reads dump files locally on target server
- For cross-database: files copied via rsync/scp between servers

### 2. **Directory Permissions**
```bash
# On database servers
mkdir -p /u01/app/oracle/admin/PROD/dpdump
chown oracle:oinstall /u01/app/oracle/admin/PROD/dpdump
chmod 755 /u01/app/oracle/admin/PROD/dpdump
```

## Playbook Examples

### Cross-Database Server-Based Refresh
```yaml
- hosts: localhost
  vars:
    # Database servers (not database hosts)
    database_servers:
      source_server: "{{ groups['oracle_source'][0] }}"
      target_server: "{{ groups['oracle_target'][0] }}"
      
    # Local database connections (no host:port)
    source_db:
      service_name: "PROD"
      username: "system"
      password: "{{ vault_source_password }}"
      
    target_db:
      service_name: "TEST"
      username: "system" 
      password: "{{ vault_target_password }}"
      
  roles:
    - oracle_schema_refresh
```

### Same Database Server-Based Refresh
```yaml
- hosts: localhost
  vars:
    database_servers:
      source_server: "prod-db-01"
      target_server: "prod-db-01"  # Same server
      
    oracle_schema_refresh:
      same_database_refresh: true
      refresh_mode: 'same_db_atomic'
      
  roles:
    - oracle_schema_refresh
```

## Task Delegation Pattern

All Oracle operations use `delegate_to`:
```yaml
- name: "Execute Oracle operation"
  shell: |
    export ORACLE_HOME={{ oracle_home }}
    export ORACLE_SID={{ oracle_sid }}
    sqlplus / as sysdba <<EOF
    -- SQL commands here
    EOF
  delegate_to: "{{ database_servers.source_server }}"
```

## Troubleshooting

### 1. **SSH Connection Issues**
```bash
# Test SSH access
ansible oracle_source -m ping -i inventory.ini

# Test Oracle user access
ansible oracle_source -m shell -a "whoami" -i inventory.ini
```

### 2. **Oracle Environment Issues**
```bash
# Test Oracle environment on server
ansible oracle_source -m shell -a "echo \$ORACLE_HOME" -i inventory.ini

# Test sqlplus access
ansible oracle_source -m shell -a "sqlplus -v" -i inventory.ini
```

### 3. **File Permission Issues**
```bash
# Check directory permissions
ansible oracle_source -m shell -a "ls -la /u01/app/oracle/admin/PROD/" -i inventory.ini

# Fix permissions if needed
ansible oracle_source -m file -a "path=/u01/app/oracle/admin/PROD/dpdump state=directory owner=oracle group=oinstall mode=0755" -i inventory.ini
```

## Migration from Control Node Approach

If migrating from control node approach:

### 1. **Remove Oracle Clients from Control Node**
- No longer need Oracle client installation on Ansible control node
- Remove ORACLE_HOME settings from control node

### 2. **Update Inventory**
- Add database server definitions
- Configure SSH access to database servers
- Set Oracle-specific variables per server

### 3. **Update Playbooks**
- Change connection variables to local format
- Ensure proper `delegate_to` usage
- Update file paths to use server-local paths

### 4. **Test Connectivity**
- Verify SSH access to all database servers
- Test Oracle environment on each server
- Validate database connections using local connection strings

This server-based approach provides better performance, security, and maintainability for Oracle schema refresh operations.
