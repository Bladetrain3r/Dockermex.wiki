Welcome to the Dockermex wiki!

# Odamex Server Manager 1.0 MVP Scope

## Core Purpose
A containerized web application that allows users to securely upload WAD files and manage Odamex server instances through a web interface.

## Key Components

### 1. Security Layer
- [x] HTTPS/SSL implementation
- [x] Basic authentication for WAD uploads
- [x] Session-based authentication for all API endpoints
- [x] Rate limiting on API
- [?] Input validation and sanitization
- [x] Role based access control
- [x] Secure file upload validation

### 2. File Management
- [x] WAD file upload system
- [x] Separation of commercial/freeware IWADs
- [x] PWAD storage and management
- [x] File type validation
- [ ] Duplicate file detection
- [ ] Basic file metadata tracking

### 3. Server Management
- [x] Docker container orchestration
- [x] Resource limits per container
- [x] Dynamic port allocation
- [x] Config file management
- [ ] Server status monitoring
- [ ] Basic logging system
- [ ] Graceful shutdown handling

### 4. Web Interface
- [x] Basic upload interface
- [x] Config selection
- [ ] Server status dashboard
- [ ] Server control panel (start/stop/restart)
- [ ] Basic error handling and user feedback
- [ ] Mobile-responsive design

### 5. API Services
- [x] File upload endpoints
- [x] Config management endpoints
- [ ] Server control endpoints
- [ ] Status monitoring endpoints
- [ ] Error handling middleware
- [ ] API documentation

## Technical Requirements

### Infrastructure
- Docker containerization for all components
- Nginx reverse proxy
- Flask backend API
- Static frontend (HTML/CSS/JS)
- Volume management for persistent storage

### Resource Constraints
- Maximum 128MB memory per container
- CPU limits (0.2-1.0 cores per container)
- Maximum 100MB upload size
- Port range: 10564-10576

### Security Requirements
- TLS 1.2/1.3 only
- Secure headers implementation
- Authentication for sensitive endpoints
- File type restrictions
- Resource access controls

## MVP Success Criteria

1. Users can:
   - Securely upload WAD files
   - Create server configurations
   - Start/stop Odamex servers
   - View running server status
   - Access basic server logs

2. System can:
   - Validate and store WAD files
   - Manage multiple server instances
   - Handle concurrent users
   - Recover from crashes
   - Maintain security boundaries

3. Administrators can:
   - Monitor system resources
   - Manage user access
   - View system logs
   - Configure system parameters

## Out of Scope for 1.0
- Master server to synchronise across hosts
- User registration system
- Advanced server customization
- Player statistics
- Chat integration
- Automated testing
- CI/CD pipeline
- Advanced monitoring
- Backup system
- Multi-node deployment

## Future Considerations
- Scaling to multiple nodes
- User management system
- Advanced monitoring and metrics
- Automated backups
- Integration with Discord/chat platforms
- Player statistics and tracking
- Advanced server customization options
