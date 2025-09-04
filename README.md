# Oracle Schema Refresh Ansible Role

A production-ready Ansible role for Oracle database schema refresh operations using Oracle Data Pump utilities (expdp/impdp). This role supports both cross-database and same-database refresh scenarios with atomic operations, comprehensive validation, and automatic rollback capabilities.

## Features

- **Database Server Operations**: All Oracle operations run directly on database servers, not control node
- **Dual-Mode Operation**: Cross-database and same-database refresh modes
- **Atomic Schema Swap**: Safe same-database refresh with zero-downtime atomic operations
- **Comprehensive Validation**: Pre and post-refresh validations with detailed reporting
- **Automatic Rollback**: Intelligent rollback procedures in case of failures
- **Parallel Processing**: Optimized Data Pump operations with configurable parallelism
- **Security**: Ansible Vault integration for credential management
- **Monitoring**: Real-time job monitoring and progress tracking
- **Flexibility**: Configurable object filtering, tablespace mapping, and custom scripts

## Requirements

- Oracle Database 11g R2 or higher
- Oracle client tools (sqlplus, expdp, impdp) installed on database servers
- SSH access to Oracle database servers from Ansible control node
- Appropriate Oracle database privileges for Data Pump operations
- Sufficient disk space for dump files on database servers
- Ansible 2.9 or higher

## Architecture

This role uses a **database server-based architecture** where all Oracle operations are executed directly on the database servers, not on the Ansible control node. This provides several advantages:

### Benefits of Server-Based Operations:
- **No Oracle Client Required**: Control node only needs SSH access, no Oracle installation required
- **Better Performance**: Local file operations and reduced network overhead
- **Enhanced Security**: Database credentials stay on database servers
- **Simplified Management**: Standard Oracle environment and familiar tools for DBAs

### Operation Flow:
```
Ansible Control Node → SSH → Database Server → Local Oracle Operations
```

For detailed information, see [DATABASE_SERVER_OPERATIONS.md](DATABASE_SERVER_OPERATIONS.md)

## Installation

1. Clone or download this role to your Ansible roles directory:
```bash
ansible-galaxy install oracle_schema_refresh
```

2. Configure Oracle database servers in your inventory:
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

3. Ensure SSH access to database servers:
```bash
# Test connectivity
ansible oracle_all -m ping -i inventory.ini

# Verify Oracle environment
ansible oracle_all -m shell -a "sqlplus -v" -i inventory.ini
```

## Usage

### Basic Cross-Database Refresh

```yaml
---
- hosts: localhost
  roles:
    - oracle_schema_refresh
  vars:
    oracle_schema_refresh:
      schemas: ['HR', 'SALES']
      refresh_mode: 'replace'
      backup_before_refresh: true
    
    # Database servers (from inventory)
    database_servers:
      source_server: "{{ groups['oracle_source'][0] }}"
      target_server: "{{ groups['oracle_target'][0] }}"
    
    # Local connections (no host:port needed)
    source_db:
      service_name: "PRODDB"
      username: "system"
      password: "{{ vault_source_password }}"
    
    target_db:
      service_name: "TESTDB"
      username: "system"
      password: "{{ vault_target_password }}"
```

### Same-Database Atomic Refresh

```yaml
---
- hosts: localhost
  roles:
    - oracle_schema_refresh
  vars:
    oracle_schema_refresh:
      schemas: ['HR']
      refresh_mode: 'same_db_atomic'
      same_database_refresh: true
      force_session_kill: true
    
    # Same server for both source and target
    database_servers:
      source_server: "prod-db-01"
      target_server: "prod-db-01"
    
    source_db:
      service_name: "PRODDB"
      username: "system"
      password: "{{ vault_db_password }}"
    
    target_db:
      service_name: "PRODDB"
      username: "system"
      password: "{{ vault_db_password }}"
```

### Advanced Configuration

```yaml
---
- hosts: localhost
  roles:
    - oracle_schema_refresh
  vars:
    oracle_schema_refresh:
      schemas: ['APP1', 'APP2']
      refresh_mode: 'replace'
      backup_before_refresh: true
      preserve_original_schema: true
      force_session_kill: false
    
    source_db:
      host: "prod-db"
      port: 1521
      service_name: "PROD"
      username: "datapump_user"
      password: "{{ vault_prod_password }}"
    
    target_db:
      host: "test-db"
      port: 1521
      service_name: "TEST"
      username: "datapump_user"
      password: "{{ vault_test_password }}"
    
    # Performance tuning
    parallel_degree: 8
    export_compression: "ALL"
    
    # Object filtering
    exclude_objects:
      - "STATISTICS"
      - "TABLE_STATISTICS"
      - "INDEX_STATISTICS"
    
    # Tablespace mapping
    tablespace_mapping:
      PROD_DATA: TEST_DATA
      PROD_INDEX: TEST_INDEX
    
    # Notification settings
    error_handling:
      send_notifications: true
      notification_email: "dba-team@company.com"
      max_retries: 3
    
    # Custom validation
    critical_tables:
      - "ORDERS"
      - "CUSTOMERS"
      - "PRODUCTS"
```

## Role Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `oracle_schema_refresh.schemas` | List of schema names to refresh | `['HR', 'SALES']` |
| `database_servers.source_server` | Source database server hostname | `"prod-db-01"` |
| `database_servers.target_server` | Target database server hostname | `"test-db-01"` |
| `source_db.service_name` | Source database service name | `"PROD"` |
| `source_db.username` | Source database username | `"system"` |
| `source_db.password` | Source database password | `"{{ vault_source_password }}"` |
| `target_db.service_name` | Target database service name | `"TEST"` |
| `target_db.username` | Target database username | `"system"` |
| `target_db.password` | Target database password | `"{{ vault_target_password }}"` |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `oracle_schema_refresh.refresh_mode` | `"replace"` | Refresh mode: replace, merge, incremental, same_db_atomic |
| `oracle_schema_refresh.same_database_refresh` | `false` | Enable same database refresh mode |
| `oracle_schema_refresh.backup_before_refresh` | `true` | Create backup before refresh |
| `oracle_schema_refresh.force_session_kill` | `false` | Force kill active sessions |
| `parallel_degree` | `4` | Number of parallel processes |
| `export_compression` | `"ALL"` | Export compression level |
| `exclude_objects` | `["STATISTICS"]` | Objects to exclude from export/import |

## Playbook Examples

### Complete Production Refresh

```yaml
---
- name: Production to Test Schema Refresh
  hosts: localhost
  gather_facts: yes
  vars_files:
    - vault.yml
  
  tasks:
    - name: Execute schema refresh
      include_role:
        name: oracle_schema_refresh
      vars:
        oracle_schema_refresh:
          schemas: ['FINANCE', 'HR', 'SALES']
          refresh_mode: 'replace'
          backup_before_refresh: true
          
        source_db:
          host: "{{ prod_db_host }}"
          port: 1521
          service_name: "PROD"
          username: "{{ prod_db_user }}"
          password: "{{ vault_prod_password }}"
          
        target_db:
          host: "{{ test_db_host }}"
          port: 1521
          service_name: "TEST"
          username: "{{ test_db_user }}"
          password: "{{ vault_test_password }}"
        
        parallel_degree: 6
        error_handling:
          send_notifications: true
          notification_email: "{{ dba_email }}"
```

### Same Database Emergency Refresh

```yaml
---
- name: Emergency Same Database Refresh
  hosts: localhost
  gather_facts: yes
  
  tasks:
    - name: Execute atomic schema refresh
      include_role:
        name: oracle_schema_refresh
      vars:
        oracle_schema_refresh:
          schemas: ['CRITICAL_APP']
          refresh_mode: 'same_db_atomic'
          same_database_refresh: true
          force_session_kill: true
          
        source_db:
          host: "{{ db_host }}"
          port: 1521
          service_name: "PROD"
          username: "system"
          password: "{{ vault_system_password }}"
          
        target_db:
          host: "{{ db_host }}"
          port: 1521
          service_name: "PROD"
          username: "system"
          password: "{{ vault_system_password }}"
```

## Directory Structure

```
roles/oracle_schema_refresh/
├── tasks/
│   ├── main.yml                 # Main orchestration
│   ├── pre_validations.yml      # Pre-refresh validations
│   ├── export_schema.yml        # Export operations
│   ├── prepare_target.yml       # Target preparation
│   ├── import_schema.yml        # Import operations
│   ├── post_validations.yml     # Post-refresh validations
│   └── rollback.yml            # Rollback procedures
├── handlers/
│   └── main.yml                # Cleanup and notification handlers
├── templates/
│   ├── export_parfile.j2       # Export parameter file template
│   ├── import_parfile.j2       # Import parameter file template
│   └── validation_queries.sql.j2 # Validation SQL template
├── vars/
│   └── main.yml                # Default variables
└── meta/
    └── main.yml                # Role metadata
```

## Error Handling and Recovery

The role includes comprehensive error handling:

1. **Automatic Rollback**: Failed operations trigger automatic cleanup
2. **Multiple Strategies**: Different rollback strategies based on refresh mode
3. **Detailed Logging**: Complete audit trail of all operations
4. **Notification System**: Email alerts for success/failure
5. **Resume Capability**: Some operations can be resumed from checkpoints

### Rollback Strategies

- **Atomic Rollback**: For same-database mode, restores original schemas from backup names
- **Backup Restore**: Restores schemas from backup dump files
- **Cleanup Only**: Removes temporary files and failed jobs

## Monitoring and Validation

### Pre-Refresh Validations
- Database connectivity tests
- Privilege verification
- Space availability checks
- Schema existence validation
- Active session detection

### Post-Refresh Validations
- Object count comparison
- Data integrity checks
- Constraint validation
- Performance testing
- User access verification

### Reports Generated
- Validation summary report
- Performance metrics
- Error logs and warnings
- Rollback reports (if applicable)

## Security Considerations

- **Credential Management**: Use Ansible Vault for all passwords
- **Audit Trail**: Complete logging of all operations
- **Privilege Separation**: Minimal required privileges
- **Encryption**: Optional dump file encryption
- **Session Management**: Secure session handling

## Troubleshooting

### Common Issues

1. **ORA-00955 (Name already used)**
   - Solution: Enable `force_session_kill` or check for conflicting objects

2. **ORA-31693 (Export/Import job failed)**
   - Solution: Check disk space and database privileges

3. **Connection timeouts**
   - Solution: Adjust `timeouts.connection_timeout` value

4. **Insufficient privileges**
   - Solution: Grant `DATAPUMP_EXP_FULL_DATABASE` and `DATAPUMP_IMP_FULL_DATABASE`

### Debug Mode

Enable verbose logging:
```yaml
logging:
  log_level: "DEBUG"
  detailed_logging: true
```

### Manual Recovery

If automatic rollback fails:
1. Check rollback report: `rollback_report_<timestamp>.txt`
2. Manually restore from backup dumps if available
3. Clean up temporary schemas and objects
4. Verify application connectivity

## Performance Tuning

### Optimization Tips

1. **Parallel Degree**: Set based on CPU cores and I/O capacity
2. **Compression**: Use `ALL` for network transfers, `METADATA_ONLY` for local
3. **Memory**: Increase SGA for large imports
4. **Storage**: Use fast storage for dump files
5. **Network**: Optimize for cross-database transfers

### Resource Planning

- **Disk Space**: 2-3x schema size for dumps and logs
- **Memory**: Minimum 2GB per parallel process
- **CPU**: Scale parallel degree with available cores
- **Network**: Consider bandwidth for cross-database operations

## Integration

### CI/CD Integration

```yaml
# Jenkins/GitLab CI example
- stage: refresh_test_data
  script:
    - ansible-playbook -i inventory refresh_schemas.yml
  only:
    - schedules
```

### Monitoring Integration

```yaml
# Custom monitoring hook
post_tasks:
  - name: Send metrics to monitoring system
    uri:
      url: "{{ monitoring_webhook_url }}"
      method: POST
      body_format: json
      body:
        refresh_duration: "{{ refresh_duration }}"
        schemas_count: "{{ oracle_schema_refresh.schemas | length }}"
        status: "{{ validation_summary.overall_status }}"
```

## License

MIT

## Author

Oracle DBA Team - Enterprise Solutions

## Support

For issues and questions:
- Check the troubleshooting section
- Review log files in the oracle directories
- Create an issue with detailed error messages and configuration
