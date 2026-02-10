# Troubleshooting

Common issues and solutions.

## Installation Issues

### Port Already in Use

**Error:** `Bind for 0.0.0.0:8080 failed: port is already allocated`

**Solution:**
```
# Check what's using the port
sudo lsof -i :8080

# Use custom port
FRONTEND_PORT=3000 ./install-trishul-snmp.sh up
```

### Docker Not Running

**Error:** `Cannot connect to Docker daemon`

**Solution:**
```
# Start Docker
sudo systemctl start docker

# Enable on boot
sudo systemctl enable docker
```

### Permission Denied

**Error:** `permission denied while trying to connect to Docker`

**Solution:**
```
# Add user to docker group
sudo usermod -aG docker $USER

# Logout and login again
```

## Runtime Issues

### Simulator Not Starting

**Symptoms:** Status shows "Stopped", no response to queries

**Solutions:**
1. Check port 1061 is free: `sudo lsof -i :1061`
2. Check logs: `docker logs trishul-snmp-backend`
3. Restart: `./install-trishul-snmp.sh restart`

### Trap Receiver Not Working

**Symptoms:** Traps not appearing, receiver shows "Stopped"

**Solutions:**
1. Check port 1162 is free: `sudo lsof -i :1162`
2. Check firewall: `sudo ufw allow 1162/udp`
3. Verify trap target: Use `127.0.0.1:1162` for testing

### MIB Upload Fails

**Error:** `Validation failed: Missing dependency`

**Solutions:**
1. Upload dependencies first (check error message)
2. Common deps: SNMPv2-SMI, SNMPv2-TC, SNMPv2-CONF
3. Download from: http://www.net-snmp.org/docs/mibs/

### Walker Returns Empty Results

**Symptoms:** Walk completes but shows no data

**Solutions:**
1. Verify device is reachable: `ping <device-ip>`
2. Check community string (default: `public`)
3. Check SNMP is enabled on device
4. Try walking `1.3.6.1.2.1.1` (system group)
5. Check device SNMP version (v1/v2c)

## Performance Issues

### Slow MIB Browser

**Symptoms:** Tree takes long to expand, browser freezes

**Solutions:**
1. Reduce expansion depth (1-2 levels)
2. Use search instead of expanding all
3. Filter by module
4. Clear browser cache

### High Memory Usage

**Symptoms:** Backend container using >1GB RAM

**Solutions:**
1. Restart backend: `docker restart trishul-snmp-backend`
2. Reduce loaded MIBs (delete unused)
3. Increase Docker memory limit

## Network Issues

### Cannot Access from Other Machines

**Symptoms:** Works on localhost, not from network

**Solutions:**
1. Check firewall: `sudo ufw allow 8080/tcp`
2. Bind to 0.0.0.0 (already default)
3. Check Docker network mode (should be `host`)

### SNMP Queries Timeout

**Symptoms:** Walker shows "Timeout" error

**Solutions:**
1. Increase timeout (default: 5s)
2. Check network connectivity
3. Verify SNMP is enabled on target
4. Check community string
5. Try SNMPv1 instead of v2c

## Data Issues

### Lost Data After Restart

**Symptoms:** MIBs, settings disappeared

**Solutions:**
1. Check volume exists: `docker volume ls | grep trishul`
2. Backup data: `./install-trishul-snmp.sh backup`
3. Restore: `./install-trishul-snmp.sh restore backup.tar.gz`

### Session Expired

**Symptoms:** Redirected to login frequently

**Solutions:**
1. Check browser cookies enabled
2. Clear browser cache
3. Re-login and check "Remember me"

## Browser Issues

### UI Not Loading

**Symptoms:** Blank page, spinner forever

**Solutions:**
1. Hard refresh: Ctrl+Shift+R (Cmd+Shift+R on Mac)
2. Clear browser cache
3. Try incognito/private mode
4. Check browser console for errors
5. Try different browser

### Buttons Not Working

**Symptoms:** Clicks do nothing, no response

**Solutions:**
1. Check browser console for JavaScript errors
2. Disable browser extensions
3. Update browser to latest version

## Getting Help

**Still stuck?**

1. Check logs:
   ```
   docker logs trishul-snmp-backend
   docker logs trishul-snmp-frontend
   ```

2. Search existing issues: [GitHub Issues](https://github.com/tosumitdhaka/trishul-snmp/issues)

3. Ask in Discussions: [GitHub Discussions](https://github.com/tosumitdhaka/trishul-snmp/discussions)

4. Open new issue: [New Issue](https://github.com/tosumitdhaka/trishul-snmp/issues/new)

**Include:**
- OS and version
- Docker version
- Error messages
- Steps to reproduce
- Logs (if applicable)
