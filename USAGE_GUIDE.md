# Oracle Schema Refresh - Same Database Server Guide

This guide explains how to use the Oracle Schema Refresh Ansible role to refresh schemas within the same Oracle database instance using atomic operations.

## Overview

The Oracle Schema Refresh role performs the following operations for same-database refresh:

1. **Export Phase**: Export source schema(s) using Oracle Data Pump (expdp)
2. **Temporary Import**: Import data into temporary schema(s) with timestamp suffix
3. **Atomic Swap**: Rename original schema to backup and temporary schema to target
4. **Validation**: Verify data integrity and object counts
5. **Cleanup**: Remove temporary objects and optionally clean up old backups

## Files Created

- `same_db_server_refresh.yml` - Main playbook for same-database refresh
- `vault.yml.sample` - Sample vault file template (create encrypted version)
- `inventory_same_db.ini` - Inventory file for database servers
- `USAGE_GUIDE.md` - This usage guide

## Quick Start

### 1. Setup Prerequisites

Ensure you have:
- Oracle Database server with Data Pump utilities
- SSH access to the database server (or local access)
- Oracle user with appropriate privileges
- Sufficient disk space for dump files

### 2. Create Encrypted Vault File

```bash
# Create encrypted vault file for passwords
ansible-vault create vault.yml

# Add the following content (use your actual passwords):
vault_source_db_password: "YourActualOraclePassword"
```

### 3. Customize Configuration

Edit `same_db_server_refresh.yml` and modify these key variables:

```yaml
oracle_schema_refresh:
  schemas:
    - "YOUR_SCHEMA_NAME"  # Replace with your actual schema name
    
  source_db:
    host: "your-db-server"      # Your database server hostname/IP
    service_name: "your-service" # Your Oracle service name
    username: "your-db-user"     # Database user (sys, system, or custom user)
    
  oracle_directories:
    export_dir: "/path/to/your/dpdump/directory"  # Actual dump directory path
```

### 4. Run the Playbook

```bash
# Test the configuration first
ansible-playbook same_db_server_refresh.yml --check --ask-vault-pass

# Run the actual refresh
ansible-playbook same_db_server_refresh.yml --ask-vault-pass

# Run with specific inventory file
ansible-playbook -i inventory_same_db.ini same_db_server_refresh.yml --ask-vault-pass

# Run with tags (execute only specific phases)
ansible-playbook same_db_server_refresh.yml --ask-vault-pass --tags "validation,export"
```

## Configuration Options

### Schema Configuration
```yaml
schemas:
  - "SCHEMA1"     # Single schema
  - "SCHEMA2"     # Multiple schemas supported
```

### Performance Tuning
```yaml
parallel_degree: 4              # Adjust based on server CPU cores
compression_level: "ALL"        # Reduces dump file size
estimate_method: "STATISTICS"   # Faster than BLOCKS method
```

### Safety Options
```yaml
backup_before_refresh: true     # Always recommended
preserve_original_schema: true  # Keeps backup with timestamp
force_session_kill: true       # Kills active sessions during refresh
```

### Validation Settings
```yaml
post_refresh_validations:
  enabled: true
  validate_constraints: true    # Check constraint integrity
  validate_indexes: true       # Verify index creation
  compare_row_counts: true     # Compare source vs target counts
```

## Operation Modes

### Same Database Atomic Refresh
- **Mode**: `same_db_atomic`
- **Process**: Export → Temp Import → Atomic Rename → Validation
- **Downtime**: Minimal (only during rename operation)
- **Rollback**: Original schema preserved with timestamp

### Safety Features
- **Atomic Operations**: Schema swap is atomic (minimal downtime)
- **Automatic Rollback**: Failed operations trigger cleanup
- **Session Management**: Active sessions are handled gracefully
- **Backup Retention**: Original schemas kept with timestamp suffix

## Monitoring and Troubleshooting

### Progress Monitoring
The playbook provides detailed output including:
- Real-time Data Pump job progress
- Object counts and validation results
- Timing information for each phase
- Error messages and rollback status

### Common Issues and Solutions

1. **Insufficient Disk Space**
   - Monitor dump directory space before running
   - Use compression to reduce file sizes
   - Clean up old dump files regularly

2. **Active Sessions**
   - Set `force_session_kill: true` to handle active sessions
   - Schedule refresh during maintenance windows
   - Coordinate with application teams

3. **Permission Issues**
   - Ensure database user has Data Pump privileges
   - Verify Oracle directory object permissions
   - Check file system permissions on dump directory

4. **Network/Connection Issues**
   - Increase timeout values for large schemas
   - Verify database listener configuration
   - Test connectivity before running refresh

### Log Files
Check these locations for detailed logs:
- Ansible output: Complete playbook execution log
- Data Pump logs: `*.log` files in dump directory
- Oracle alert log: Database-level errors and warnings

## Advanced Usage

### Running Specific Phases
```bash
# Run only validation
ansible-playbook same_db_server_refresh.yml --tags "validation" --ask-vault-pass

# Run export and import only
ansible-playbook same_db_server_refresh.yml --tags "export,import" --ask-vault-pass

# Skip validations
ansible-playbook same_db_server_refresh.yml --skip-tags "validation" --ask-vault-pass
```

### Custom Oracle Directories
```yaml
oracle_directories:
  export_dir: "/custom/export/path"
  import_dir: "/custom/import/path"
```

### Multiple Schema Refresh
```yaml
schemas:
  - "HR"
  - "SALES" 
  - "FINANCE"
```

## Best Practices

1. **Planning**
   - Test in non-production environment first
   - Plan maintenance windows for production refreshes
   - Coordinate with application teams

2. **Performance**
   - Adjust `parallel_degree` based on server capacity
   - Use compression for large schemas
   - Monitor system resources during refresh

3. **Safety**
   - Always enable backup options
   - Test rollback procedures
   - Verify post-refresh validations

4. **Maintenance**
   - Clean up old dump files regularly
   - Monitor disk space in dump directories
   - Review and update timeout values as needed

## Support and Troubleshooting

For issues or questions:
1. Review the Ansible playbook output for specific error messages
2. Check Oracle Data Pump log files in the dump directory
3. Verify database connectivity and permissions
4. Consult Oracle documentation for Data Pump specific issues

## Example Commands

```bash
# Complete refresh with verbose output
ansible-playbook same_db_server_refresh.yml -vv --ask-vault-pass

# Dry run to test configuration
ansible-playbook same_db_server_refresh.yml --check --ask-vault-pass

# Run with custom inventory
ansible-playbook -i custom_inventory.ini same_db_server_refresh.yml --ask-vault-pass
```
