# iMachine Notification Service

A modern Spring Boot application providing Server-Sent Events (SSE) for real-time iMachine device notifications. This service enables broadcasting notifications from iMachine devices to multiple Angular UI workstations in real-time.

## Features

- **Real-time SSE Streaming** - Instant notification delivery to connected clients
- **Dual Streaming Support** - Global broadcasts and workstation-specific notifications
- **Connection Management** - Automatic connection cleanup and health monitoring
- **Heartbeat System** - Keeps connections alive and detects dead connections
- **RESTful API** - Clean endpoints for notification management
- **Production Ready** - Comprehensive error handling, logging, and monitoring
- **Modern Java** - Built with Java 17, Spring Boot 3.2, and Java Records

## Project Structure

```
src/main/java/com/imachine/notification/
├── iMachineNotificationApplication.java   # Main Spring Boot application entry point
├── model/
│   └── iMachineNotification.java          # Data model for notifications
├── service/
│   ├── SSEConnectionManager.java          # Manages SSE connections and broadcasting
│   └── SSENotificationService.java        # High-level notification service layer
├── controller/
│   └── SSEController.java                 # REST API endpoints for notifications
└── config/
    ├── ScheduledTasks.java                # Background tasks (heartbeat, cleanup)
    └── WebConfig.java                     # Web configuration (CORS, async support)
```

## File-by-File Explanation

### Core Application Files

#### `build.gradle`
**Purpose**: Gradle build configuration file  
**Why Created**: Defines project dependencies, Java version, and build tasks. Essential for managing Spring Boot dependencies and building the application.
**Key Features**:
- Spring Boot 3.2.1 with Java 17 compatibility
- Web, validation, and actuator starters
- Development tools for hot reloading

#### `application.yml`
**Purpose**: Spring Boot configuration file  
**Why Created**: Centralizes all application settings in a readable YAML format instead of properties files.
**Key Configurations**:
- Server port and Tomcat settings
- Jackson JSON serialization settings
- Logging configuration with file output
- Actuator endpoints for monitoring

### Java Application Files

#### `iMachineNotificationApplication.java`
**Purpose**: Main Spring Boot application entry point  
**Why Created**: Required bootstrap class that starts the Spring application context and enables async/scheduling features.
**Key Annotations**:
- `@SpringBootApplication`: Combines configuration, component scan, and auto-configuration
- `@EnableAsync`: Enables asynchronous method execution
- `@EnableScheduling`: Enables scheduled task execution for heartbeat system

#### `model/iMachineNotification.java`
**Purpose**: Immutable data model representing iMachine notifications  
**Why Created**: 
- Defines the structure of notifications sent from iMachine devices
- Uses modern Java Records for immutability and reduced boilerplate
- Provides factory methods for creating different types of notifications
- Includes validation annotations for data integrity

**Key Features**:
- JSON serialization/deserialization support
- Automatic priority determination based on message content
- Nested records for metadata organization
- Enums for type safety (NotificationType, NotificationPriority)

#### `service/SSEConnectionManager.java`
**Purpose**: Low-level SSE connection lifecycle management  
**Why Created**: 
- Abstracts complex SSE connection handling from business logic
- Manages connection pools for both global and workstation-specific streams
- Implements automatic cleanup of dead/timeout connections
- Provides thread-safe operations for concurrent access

**Key Responsibilities**:
- Creating and configuring SseEmitter instances
- Setting up connection callbacks (completion, timeout, error)
- Broadcasting messages to multiple connections efficiently
- Maintaining connection statistics and health monitoring
- Automatic removal of failed connections

#### `service/SSENotificationService.java`
**Purpose**: High-level business logic for notification management  
**Why Created**:
- Provides clean API for sending notifications without dealing with SSE internals
- Handles JSON serialization/deserialization
- Implements business rules for notification routing
- Centralizes error handling and logging

**Key Features**:
- Sends notifications to all connected clients
- Sends targeted notifications to specific workstations
- Custom event broadcasting capability
- Comprehensive error handling and logging

#### `controller/SSEController.java`
**Purpose**: REST API endpoints for notification system  
**Why Created**:
- Exposes SSE streaming endpoints for clients to connect
- Provides REST APIs for sending notifications programmatically
- Handles HTTP-level concerns (CORS, validation, error responses)
- Includes testing endpoints for development and debugging

**API Endpoints Provided**:
- `GET /stream`: Global SSE subscription
- `GET /stream/workstation/{id}`: Workstation-specific SSE subscription
- `POST /send`: Send notification to all clients
- `POST /send/workstation/{id}`: Send to specific workstation
- `GET /stats`: Connection statistics
- `POST /test/{type}`: Send test notifications

#### `config/ScheduledTasks.java`
**Purpose**: Background maintenance and monitoring tasks  
**Why Created**:
- Implements heartbeat mechanism to keep connections alive
- Provides periodic health checks and statistics logging
- Enables proactive connection cleanup
- Supports monitoring and observability

**Scheduled Tasks**:
- Heartbeat every 30 seconds to detect dead connections
- Connection statistics logging every minute
- Automatic cleanup of stale connections

#### `config/WebConfig.java`
**Purpose**: Web layer configuration for Spring MVC  
**Why Created**:
- Configures CORS settings for cross-origin requests (essential for Angular/React clients)
- Sets up async support with proper timeout values
- Optimizes for SSE streaming requirements

### Configuration Files

#### `Dockerfile`
**Purpose**: Docker containerization configuration  
**Why Created**: 
- Enables containerized deployment for consistency across environments
- Uses OpenJDK 17 slim image for optimal size and security
- Configures proper working directory and port exposure
**Benefits**: Easy deployment, environment consistency, scalability

#### `docker-compose.yml`
**Purpose**: Multi-container application orchestration  
**Why Created**:
- Simplifies deployment with single command (`docker-compose up`)
- Manages environment variables and volume mounts
- Configures restart policies for production reliability
**Use Case**: Local development and simple production deployments

#### `application-production.yml`
**Purpose**: Production-specific configuration overrides  
**Why Created**:
- Optimizes settings for production environment
- Disables development features (pretty-printing, verbose logging)
- Configures compression and thread pool optimization
- Sets up proper log rotation and file management

## Architectural Design Decisions

### Why Server-Sent Events (SSE)?

**SSE was chosen over WebSockets because**:
- **Simpler Implementation**: SSE is unidirectional (server-to-client), perfect for notifications
- **Better Browser Support**: Native browser support with automatic reconnection
- **HTTP/2 Friendly**: Works well with HTTP/2 multiplexing
- **Firewall Friendly**: Uses standard HTTP, fewer network issues
- **Built-in Reconnection**: Automatic retry mechanism in browsers

### Why Spring Boot 3.2 + Java 17?

**Modern Technology Stack Benefits**:
- **Records**: Immutable data models with less boilerplate
- **Pattern Matching**: Cleaner switch expressions
- **Virtual Threads**: Better scalability (future upgrade path)
- **Native Image**: GraalVM compilation support
- **Security**: Latest security patches and features

### Why Separate Connection Manager?

**Separation of Concerns**:
- **SSEConnectionManager**: Handles low-level SSE mechanics
- **SSENotificationService**: Manages business logic
- **Benefits**: Easier testing, better maintainability, clear responsibilities

### Why Thread-Safe Collections?

**Concurrent Access Requirements**:
- `CopyOnWriteArrayList`: Optimized for read-heavy operations (broadcasting)
- `ConcurrentHashMap`: Thread-safe workstation mapping
- `AtomicLong`: Safe connection ID generation
- **Reason**: Multiple threads sending notifications simultaneously

## Integration Architecture

### How iMachine Devices Connect

```
iMachine Device → HTTP POST → Spring Boot → SSE Broadcast → Angular/React UI
                                    ↓
                              Connection Manager
                                    ↓
                              WebSocket Alternative
```

### Connection Flow Explanation

1. **Device Integration**: iMachine devices send HTTP POST requests with notification data
2. **Validation**: Spring Boot validates incoming data using Bean Validation
3. **Processing**: Notification service processes and routes messages
4. **Broadcasting**: Connection manager sends to appropriate SSE streams
5. **Client Reception**: Angular/React clients receive real-time notifications

### Why This Architecture Works

**Scalability**: 
- Stateless HTTP for device integration
- Efficient SSE for real-time delivery
- Thread-safe concurrent handling

**Reliability**:
- Automatic connection cleanup
- Heartbeat mechanism
- Graceful error handling

**Maintainability**:
- Clear separation of concerns
- Comprehensive logging
- Well-defined APIs

## Common Use Cases

### Production Line Monitoring
```java
// Device sends detection notification
POST /api/notifications/send
{
  "deviceId": "IMACHINE-LINE-A-001",
  "message": "Quality check completed - PASS",
  "type": "DETECTION",
  "metadata": {
    "orderId": "ORD-2024-001",
    "location": "Production Line A"
  }
}
```

### Critical Alert Handling
```java
// Device sends urgent alert to specific workstation
POST /api/notifications/send/workstation/CONTROL-ROOM-01
{
  "deviceId": "IMACHINE-SENSOR-003",
  "message": "Temperature threshold exceeded - CRITICAL",
  "type": "ALERT",
  "priority": "CRITICAL"
}
```

### System Status Updates
```java
// Device sends routine status update
POST /api/notifications/send
{
  "deviceId": "IMACHINE-SYSTEM-MONITOR",
  "message": "Daily maintenance check completed",
  "type": "INFO",
  "priority": "LOW"
}
```

## Development Workflow

### Local Development Setup

1. **Prerequisites Setup**: Install Java 17, Gradle 8.0+
2. **Project Creation**: Initialize Spring Boot project with dependencies
3. **Configuration**: Set up application.yml with development settings
4. **Implementation**: Create classes in logical order (models → services → controllers)
5. **Testing**: Write unit tests for each component
6. **Integration Testing**: Test SSE connections and API endpoints

### File Creation Order (Recommended)

1. **build.gradle** - Set up dependencies first
2. **application.yml** - Configure basic settings
3. **iMachineNotificationApplication.java** - Bootstrap application
4. **iMachineNotification.java** - Define data model
5. **SSEConnectionManager.java** - Core SSE functionality
6. **SSENotificationService.java** - Business logic layer
7. **SSEController.java** - REST API endpoints
8. **WebConfig.java** - Web configuration
9. **ScheduledTasks.java** - Background maintenance

### Testing Strategy

**Unit Tests**: Test each class in isolation
- Mock dependencies using Mockito
- Test business logic and edge cases
- Verify error handling

**Integration Tests**: Test complete workflows
- Test SSE connection establishment
- Verify notification broadcasting
- Test API endpoints end-to-end

**Load Tests**: Simulate production load
- Test concurrent connections
- Measure memory usage
- Verify performance under stress

## Quick Start

### Prerequisites

- Java 17 or higher
- Gradle 8.0 or higher

### Installation

1. **Clone and setup the project:**
   ```bash
   mkdir imachine-notification-service
   cd imachine-notification-service
   ```

2. **Create `build.gradle`:**
   ```gradle
   plugins {
       id 'java'
       id 'org.springframework.boot' version '3.2.1'
       id 'io.spring.dependency-management' version '1.1.4'
   }

   group = 'com.imachine'
   version = '1.0.0'
   java.sourceCompatibility = JavaVersion.VERSION_17

   repositories {
       mavenCentral()
   }

   dependencies {
       implementation 'org.springframework.boot:spring-boot-starter-web'
       implementation 'org.springframework.boot:spring-boot-starter-validation'
       implementation 'org.springframework.boot:spring-boot-starter-actuator'
       developmentOnly 'org.springframework.boot:spring-boot-devtools'
       testImplementation 'org.springframework.boot:spring-boot-starter-test'
   }
   ```

3. **Create `src/main/resources/application.yml`:**
   ```yaml
   spring:
     application:
       name: imachine-notification-service
     
     jackson:
       serialization:
         write-dates-as-timestamps: false
         indent-output: true
       deserialization:
         fail-on-unknown-properties: false
       default-property-inclusion: non_null
       date-format: "yyyy-MM-dd'T'HH:mm:ss"
     
     management:
       endpoints:
         web:
           exposure:
             include: health,info,metrics
           base-path: /actuator
       endpoint:
         health:
           show-details: when-authorized

   server:
     port: 8080
     tomcat:
       threads:
         max: 200
         min-spare: 10

   logging:
     level:
       com.imachine.notification: INFO
       org.springframework.web.servlet.mvc.method.annotation.SseEmitter: DEBUG
       root: WARN
     pattern:
       console: '%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n'
     file:
       name: logs/imachine-notification.log
   ```

4. **Run the application:**
   ```bash
   ./gradlew bootRun
   ```

The service will start on `http://localhost:8080`

## API Endpoints

### SSE Streaming Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/notifications/stream` | GET | Subscribe to global notification stream |
| `/api/notifications/stream/workstation/{workstationId}` | GET | Subscribe to workstation-specific notifications |

### Notification Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/notifications/send` | POST | Send notification to all connected clients |
| `/api/notifications/send/workstation/{workstationId}` | POST | Send notification to specific workstation |
| `/api/notifications/stats` | GET | Get connection statistics |
| `/api/notifications/test/{type}` | POST | Send test notification (types: alert, error, detection, info) |

### Health & Monitoring

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/actuator/health` | GET | Application health status |
| `/actuator/metrics` | GET | Application metrics |

## Usage Examples

### Testing SSE Connections

```bash
# Connect to global notification stream
curl -N -H "Accept: text/event-stream" http://localhost:8080/api/notifications/stream

# Connect to workstation-specific stream
curl -N -H "Accept: text/event-stream" http://localhost:8080/api/notifications/stream/workstation/WS-001
```

### Sending Notifications

```bash
# Send test alert notification
curl -X POST http://localhost:8080/api/notifications/test/alert

# Send custom notification
curl -X POST http://localhost:8080/api/notifications/send \
  -H "Content-Type: application/json" \
  -d '{
    "id": "custom-001",
    "timestamp": "2024-01-15T10:30:00",
    "deviceId": "IMACHINE-001",
    "message": "Custom notification message",
    "type": "DETECTION",
    "priority": "HIGH",
    "imageUrl": "/images/detection_001.jpg",
    "metadata": {
      "orderId": "ORD-12345",
      "location": "Production Line A",
      "workstationId": "WS-001"
    }
  }'

# Check connection statistics
curl http://localhost:8080/api/notifications/stats
```

## Data Models

### iMachineNotification

```java
public record iMachineNotification(
    String id,                    // Unique notification ID
    LocalDateTime timestamp,      // When notification was created
    String deviceId,             // iMachine device identifier
    String message,              // Notification message
    String imageUrl,             // Optional image URL
    NotificationType type,       // DETECTION, ALERT, ERROR, WARNING, INFO
    NotificationPriority priority, // LOW, MEDIUM, HIGH, CRITICAL
    NotificationMetadata metadata // Additional context
) {}
```

### NotificationMetadata

```java
public record NotificationMetadata(
    String orderId,              // Associated order ID
    String location,             // Physical location
    String workstationId,        // Target workstation
    Map<String, Object> additionalData // Custom data
) {}
```

## SSE Event Types

The service sends the following SSE events:

- **`connection`** - Connection establishment confirmation
- **`notification`** - iMachine device notifications
- **`heartbeat`** - Keep-alive messages (every 30 seconds)

### Sample SSE Response

```
event: notification
id: imachine-notification-001
data: {
  "id": "imachine-notification-001",
  "timestamp": "2024-01-15T10:30:00",
  "deviceId": "IMACHINE-001",
  "message": "Object detected in production line",
  "type": "DETECTION",
  "priority": "MEDIUM",
  "imageUrl": "/images/detection_001.jpg",
  "metadata": {
    "orderId": "ORD-12345",
    "location": "Production Line A",
    "workstationId": "WS-001"
  }
}
```

## Source Code

### Main Application Class

```java
package com.imachine.notification;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableAsync
@EnableScheduling
public class iMachineNotificationApplication {
    public static void main(String[] args) {
        SpringApplication.run(iMachineNotificationApplication.class, args);
    }
}
```

### iMachineNotification Model

```java
package com.imachine.notification.model;

import com.fasterxml.jackson.annotation.JsonFormat;
import com.fasterxml.jackson.annotation.JsonInclude;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.time.LocalDateTime;
import java.util.Map;
import java.util.UUID;

@JsonInclude(JsonInclude.Include.NON_NULL)
public record iMachineNotification(
    String id,
    
    @JsonFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    LocalDateTime timestamp,
    
    @NotBlank(message = "Device ID is required")
    String deviceId,
    
    @NotBlank(message = "Message is required") 
    String message,
    
    String imageUrl,
    
    @NotNull
    NotificationType type,
    
    NotificationPriority priority,
    
    NotificationMetadata metadata
) {
    
    public static iMachineNotification create(String deviceId, String message, NotificationType type) {
        return new iMachineNotification(
            UUID.randomUUID().toString(),
            LocalDateTime.now(),
            deviceId,
            message,
            null,
            type,
            NotificationPriority.MEDIUM,
            null
        );
    }
    
    public static iMachineNotification createWithImage(String deviceId, String message, 
            NotificationType type, String imageUrl, NotificationMetadata metadata) {
        return new iMachineNotification(
            UUID.randomUUID().toString(),
            LocalDateTime.now(),
            deviceId,
            message,
            imageUrl,
            type,
            determinePriority(message, type),
            metadata
        );
    }
    
    private static NotificationPriority determinePriority(String message, NotificationType type) {
        String lowerMessage = message.toLowerCase();
        
        if (type == NotificationType.ERROR || lowerMessage.contains("critical") || lowerMessage.contains("emergency")) {
            return NotificationPriority.CRITICAL;
        } else if (type == NotificationType.ALERT || lowerMessage.contains("urgent") || lowerMessage.contains("high")) {
            return NotificationPriority.HIGH;
        } else if (lowerMessage.contains("low") || type == NotificationType.INFO) {
            return NotificationPriority.LOW;
        }
        return NotificationPriority.MEDIUM;
    }
    
    public record NotificationMetadata(
        String orderId,
        String location,
        String workstationId,
        Map<String, Object> additionalData
    ) {
        public static NotificationMetadata create(String orderId, String location, String workstationId) {
            return new NotificationMetadata(orderId, location, workstationId, null);
        }
    }
    
    public enum NotificationType {
        DETECTION, ALERT, ERROR, WARNING, INFO
    }
    
    public enum NotificationPriority {
        LOW, MEDIUM, HIGH, CRITICAL
    }
}
```

### SSE Connection Manager

```java
package com.imachine.notification.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicLong;

@Component
public class SSEConnectionManager {
    
    private static final Logger logger = LoggerFactory.getLogger(SSEConnectionManager.class);
    private static final long SSE_TIMEOUT = 30 * 60 * 1000L; // 30 minutes
    
    private final CopyOnWriteArrayList<SseEmitter> globalEmitters = new CopyOnWriteArrayList<>();
    private final ConcurrentHashMap<String, SseEmitter> workstationEmitters = new ConcurrentHashMap<>();
    private final AtomicLong connectionIdGenerator = new AtomicLong(0);
    
    public SseEmitter createGlobalConnection() {
        long connectionId = connectionIdGenerator.incrementAndGet();
        SseEmitter emitter = new SseEmitter(SSE_TIMEOUT);
        
        setupEmitterCallbacks(emitter, "global-" + connectionId, () -> globalEmitters.remove(emitter));
        globalEmitters.add(emitter);
        
        sendConnectionConfirmation(emitter, "global", connectionId);
        logger.info("Created global SSE connection: global-{}, total global: {}", 
                   connectionId, globalEmitters.size());
        
        return emitter;
    }
    
    public SseEmitter createWorkstationConnection(String workstationId) {
        long connectionId = connectionIdGenerator.incrementAndGet();
        SseEmitter emitter = new SseEmitter(SSE_TIMEOUT);
        
        // Remove existing connection for this workstation
        SseEmitter existing = workstationEmitters.put(workstationId, emitter);
        if (existing != null) {
            try {
                existing.complete();
                logger.info("Replaced existing connection for workstation: {}", workstationId);
            } catch (Exception e) {
                logger.debug("Error completing existing connection for workstation: {}", workstationId);
            }
        }
        
        setupEmitterCallbacks(emitter, workstationId, () -> {
            workstationEmitters.remove(workstationId, emitter);
        });
        
        sendConnectionConfirmation(emitter, workstationId, connectionId);
        logger.info("Created workstation SSE connection: {}, total workstations: {}", 
                   workstationId, workstationEmitters.size());
        
        return emitter;
    }
    
    private void setupEmitterCallbacks(SseEmitter emitter, String connectionId, Runnable onRemove) {
        emitter.onCompletion(() -> {
            onRemove.run();
            logger.debug("SSE connection completed: {}", connectionId);
        });
        
        emitter.onTimeout(() -> {
            onRemove.run();
            logger.debug("SSE connection timed out: {}", connectionId);
        });
        
        emitter.onError((ex) -> {
            onRemove.run();
            logger.debug("SSE connection error: {}", connectionId, ex);
        });
    }
    
    private void sendConnectionConfirmation(SseEmitter emitter, String type, long connectionId) {
        try {
            String confirmationData = String.format(
                "{\"type\":\"connection\",\"status\":\"connected\",\"connectionType\":\"%s\",\"connectionId\":%d,\"timestamp\":\"%s\"}",
                type, connectionId, java.time.LocalDateTime.now()
            );
            emitter.send(SseEmitter.event().name("connection").data(confirmationData));
        } catch (IOException e) {
            logger.error("Failed to send connection confirmation", e);
        }
    }
    
    public void broadcastToAll(String eventName, String data, String eventId) {
        int totalSent = 0;
        
        // Send to global connections
        totalSent += sendToEmitters(globalEmitters, eventName, data, eventId, "global");
        
        // Send to workstation connections
        for (var entry : workstationEmitters.entrySet()) {
            try {
                entry.getValue().send(SseEmitter.event()
                    .name(eventName)
                    .data(data)
                    .id(eventId)
                    .reconnectTime(1000));
                totalSent++;
            } catch (IOException e) {
                logger.warn("Failed to send to workstation {}, removing", entry.getKey());
                workstationEmitters.remove(entry.getKey());
            }
        }
        
        logger.debug("Broadcast {} to {} connections", eventName, totalSent);
    }
    
    public boolean sendToWorkstation(String workstationId, String eventName, String data, String eventId) {
        SseEmitter emitter = workstationEmitters.get(workstationId);
        if (emitter == null) {
            logger.warn("No connection found for workstation: {}", workstationId);
            return false;
        }
        
        try {
            emitter.send(SseEmitter.event()
                .name(eventName)
                .data(data)
                .id(eventId)
                .reconnectTime(1000));
            logger.debug("Sent {} to workstation: {}", eventName, workstationId);
            return true;
        } catch (IOException e) {
            logger.warn("Failed to send to workstation {}, removing connection", workstationId);
            workstationEmitters.remove(workstationId);
            return false;
        }
    }
    
    private int sendToEmitters(CopyOnWriteArrayList<SseEmitter> emitters, String eventName, 
                              String data, String eventId, String type) {
        int sent = 0;
        
        emitters.removeIf(emitter -> {
            try {
                emitter.send(SseEmitter.event()
                    .name(eventName)
                    .data(data)
                    .id(eventId)
                    .reconnectTime(1000));
                return false; // Keep emitter
            } catch (IOException e) {
                logger.debug("Removing dead {} connection", type);
                return true; // Remove emitter
            }
        });
        
        return emitters.size();
    }
    
    public void sendHeartbeat() {
        String heartbeatData = String.format(
            "{\"type\":\"heartbeat\",\"timestamp\":\"%s\",\"connections\":{\"global\":%d,\"workstations\":%d}}",
            java.time.LocalDateTime.now(), globalEmitters.size(), workstationEmitters.size()
        );
        
        broadcastToAll("heartbeat", heartbeatData, "heartbeat-" + System.currentTimeMillis());
    }
    
    public ConnectionStats getStats() {
        return new ConnectionStats(
            globalEmitters.size() + workstationEmitters.size(),
            globalEmitters.size(),
            workstationEmitters.size(),
            workstationEmitters.keySet()
        );
    }
    
    public record ConnectionStats(
        int totalConnections,
        int globalConnections, 
        int workstationConnections,
        java.util.Set<String> connectedWorkstations
    ) {}
}
```

### SSE Notification Service

```java
package com.imachine.notification.service;

import com.imachine.notification.model.iMachineNotification;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class SSENotificationService {
    
    private static final Logger logger = LoggerFactory.getLogger(SSENotificationService.class);
    
    private final SSEConnectionManager connectionManager;
    private final ObjectMapper objectMapper;
    
    public SSENotificationService(SSEConnectionManager connectionManager, ObjectMapper objectMapper) {
        this.connectionManager = connectionManager;
        this.objectMapper = objectMapper;
    }
    
    public void sendNotificationToAll(iMachineNotification notification) {
        logger.info("Broadcasting notification {} from device {}", 
                   notification.id(), notification.deviceId());
        
        try {
            String notificationJson = objectMapper.writeValueAsString(notification);
            connectionManager.broadcastToAll("notification", notificationJson, notification.id());
            
            logger.debug("Successfully broadcast notification: {}", notification.id());
        } catch (Exception e) {
            logger.error("Failed to serialize and send notification: {}", notification.id(), e);
        }
    }
    
    public boolean sendNotificationToWorkstation(String workstationId, iMachineNotification notification) {
        logger.info("Sending notification {} to workstation {} from device {}", 
                   notification.id(), workstationId, notification.deviceId());
        
        try {
            String notificationJson = objectMapper.writeValueAsString(notification);
            boolean sent = connectionManager.sendToWorkstation(workstationId, "notification", 
                                                              notificationJson, notification.id());
            
            if (sent) {
                logger.debug("Successfully sent notification to workstation: {} -> {}", 
                           workstationId, notification.id());
            }
            
            return sent;
        } catch (Exception e) {
            logger.error("Failed to serialize and send notification to workstation {}: {}", 
                        workstationId, notification.id(), e);
            return false;
        }
    }
    
    public void sendCustomEvent(String eventName, Object data) {
        try {
            String jsonData = objectMapper.writeValueAsString(data);
            connectionManager.broadcastToAll(eventName, jsonData, eventName + "-" + System.currentTimeMillis());
        } catch (Exception e) {
            logger.error("Failed to send custom event: {}", eventName, e);
        }
    }
}
```

### SSE Controller

```java
package com.imachine.notification.controller;

import com.imachine.notification.model.iMachineNotification;
import com.imachine.notification.service.SSEConnectionManager;
import com.imachine.notification.service.SSENotificationService;
import jakarta.validation.Valid;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RestController
@RequestMapping("/api/notifications")
@CrossOrigin(origins = "*", maxAge = 3600)
public class SSEController {
    
    private static final Logger logger = LoggerFactory.getLogger(SSEController.class);
    
    private final SSEConnectionManager connectionManager;
    private final SSENotificationService notificationService;
    
    public SSEController(SSEConnectionManager connectionManager, SSENotificationService notificationService) {
        this.connectionManager = connectionManager;
        this.notificationService = notificationService;
    }
    
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribeToNotifications() {
        logger.info("New client subscribing to global notification stream");
        return connectionManager.createGlobalConnection();
    }
    
    @GetMapping(value = "/stream/workstation/{workstationId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribeToWorkstationNotifications(@PathVariable String workstationId) {
        logger.info("Workstation {} subscribing to notification stream", workstationId);
        return connectionManager.createWorkstationConnection(workstationId);
    }
    
    @PostMapping("/send")
    public ResponseEntity<ApiResponse> sendNotification(@Valid @RequestBody iMachineNotification notification) {
        logger.info("API request to send notification: {} from device {}", 
                   notification.id(), notification.deviceId());
        
        try {
            notificationService.sendNotificationToAll(notification);
            return ResponseEntity.ok(new ApiResponse("success", "Notification sent to all subscribers"));
        } catch (Exception e) {
            logger.error("Failed to send notification via API", e);
            return ResponseEntity.internalServerError()
                    .body(new ApiResponse("error", "Failed to send notification: " + e.getMessage()));
        }
    }
    
    @PostMapping("/send/workstation/{workstationId}")
    public ResponseEntity<ApiResponse> sendWorkstationNotification(
            @PathVariable String workstationId,
            @Valid @RequestBody iMachineNotification notification) {
        
        logger.info("API request to send notification to workstation {}: {} from device {}", 
                   workstationId, notification.id(), notification.deviceId());
        
        try {
            boolean sent = notificationService.sendNotificationToWorkstation(workstationId, notification);
            
            if (sent) {
                return ResponseEntity.ok(new ApiResponse("success", 
                    "Notification sent to workstation " + workstationId));
            } else {
                return ResponseEntity.badRequest()
                    .body(new ApiResponse("error", "Workstation " + workstationId + " not connected"));
            }
        } catch (Exception e) {
            logger.error("Failed to send workstation notification via API", e);
            return ResponseEntity.internalServerError()
                    .body(new ApiResponse("error", "Failed to send notification: " + e.getMessage()));
        }
    }
    
    @GetMapping("/stats")
    public ResponseEntity<SSEConnectionManager.ConnectionStats> getConnectionStats() {
        return ResponseEntity.ok(connectionManager.getStats());
    }
    
    @PostMapping("/test/{type}")
    public ResponseEntity<ApiResponse> sendTestNotification(@PathVariable String type) {
        iMachineNotification testNotification = createTestNotification(type);
        notificationService.sendNotificationToAll(testNotification);
        
        return ResponseEntity.ok(new ApiResponse("success", 
            "Test notification sent: " + testNotification.type()));
    }
    
    private iMachineNotification createTestNotification(String type) {
        return switch (type.toLowerCase()) {
            case "alert" -> iMachineNotification.createWithImage(
                "IMACHINE-TEST-001", 
                "Test alert: Quality issue detected",
                iMachineNotification.NotificationType.ALERT,
                "/images/test_alert.jpg",
                iMachineNotification.NotificationMetadata.create("TEST-ORD-001", "Test Line A", "WS-TEST-001")
            );
            case "error" -> iMachineNotification.create(
                "IMACHINE-TEST-002", 
                "Test error: Device communication failure", 
                iMachineNotification.NotificationType.ERROR
            );
            case "detection" -> iMachineNotification.createWithImage(
                "IMACHINE-TEST-003", 
                "Test detection: Object identified in production line",
                iMachineNotification.NotificationType.DETECTION,
                "/images/test_detection.jpg",
                iMachineNotification.NotificationMetadata.create("TEST-ORD-002", "Test Line B", "WS-TEST-002")
            );
            default -> iMachineNotification.create(
                "IMACHINE-TEST-004", 
                "Test info: System status update", 
                iMachineNotification.NotificationType.INFO
            );
        };
    }
    
    public record ApiResponse(String status, String message) {}
}
```

### Scheduled Tasks

```java
package com.imachine.notification.config;

import com.imachine.notification.service.SSEConnectionManager;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.Scheduled;

@Configuration
public class ScheduledTasks {
    
    private static final Logger logger = LoggerFactory.getLogger(ScheduledTasks.class);
    
    private final SSEConnectionManager connectionManager;
    
    public ScheduledTasks(SSEConnectionManager connectionManager) {
        this.connectionManager = connectionManager;
    }
    
    @Scheduled(fixedRate = 30000) // Every 30 seconds
    public void sendHeartbeat() {
        connectionManager.sendHeartbeat();
    }
    
    @Scheduled(fixedRate = 60000) // Every minute 
    public void logConnectionStats() {
        var stats = connectionManager.getStats();
        logger.info("SSE Connection Stats - Total: {}, Global: {}, Workstations: {} [{}]", 
                   stats.totalConnections(), 
                   stats.globalConnections(), 
                   stats.workstationConnections(),
                   String.join(", ", stats.connectedWorkstations()));
    }
}
```

### Web Configuration

```java
package com.imachine.notification.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.AsyncSupportConfigurer;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void configureAsyncSupport(AsyncSupportConfigurer configurer) {
        configurer.setDefaultTimeout(30 * 60 * 1000); // 30 minutes
    }
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOriginPatterns("*")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(false)
                .maxAge(3600);
    }
}
```

## Integration Guidelines

### For Angular Applications

```typescript
// notification.service.ts
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable({providedIn: 'root'})
export class NotificationService {
  
  subscribeToNotifications(workstationId?: string): Observable<any> {
    const url = workstationId 
      ? `http://localhost:8080/api/notifications/stream/workstation/${workstationId}`
      : 'http://localhost:8080/api/notifications/stream';
      
    return new Observable(observer => {
      const eventSource = new EventSource(url);
      
      eventSource.onmessage = event => observer.next(JSON.parse(event.data));
      eventSource.onerror = error => observer.error(error);
      
      return () => eventSource.close();
    });
  }
}
```

### For .NET Applications

```csharp
// NotificationService.cs
using System.Text.Json;

public class NotificationService
{
    private readonly HttpClient _httpClient;
    
    public NotificationService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }
    
    public async IAsyncEnumerable<iMachineNotification> SubscribeToNotifications(
        string workstationId = null)
    {
        var url = string.IsNullOrEmpty(workstationId) 
            ? "http://localhost:8080/api/notifications/stream"
            : $"http://localhost:8080/api/notifications/stream/workstation/{workstationId}";
            
        using var response = await _httpClient.GetAsync(url, HttpCompletionOption.ResponseHeadersRead);
        using var stream = await response.Content.ReadAsStreamAsync();
        using var reader = new StreamReader(stream);
        
        string line;
        while ((line = await reader.ReadLineAsync()) != null)
        {
            if (line.StartsWith("data: "))
            {
                var json = line.Substring(6); // Remove "data: " prefix
                var notification = JsonSerializer.Deserialize<iMachineNotification>(json);
                yield return notification;
            }
        }
    }
}
```

## Deployment

### Docker Support

Create `Dockerfile`:

```dockerfile
FROM openjdk:17-jdk-slim

WORKDIR /app

COPY build/libs/imachine-notification-service-1.0.0.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  imachine-notification:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=production
    volumes:
      - ./logs:/app/logs
    restart: unless-stopped
```

### Production Configuration

Create `application-production.yml`:

```yaml
spring:
  jackson:
    serialization:
      indent-output: false

server:
  port: 8080
  tomcat:
    threads:
      max: 500
      min-spare: 50
  compression:
    enabled: true
    mime-types: application/json,text/event-stream

logging:
  level:
    com.imachine.notification: INFO
    org.springframework.web.servlet.mvc.method.annotation.SseEmitter: WARN
    root: WARN
  file:
    name: /app/logs/imachine-notification.log
    max-size: 100MB
    max-history: 30
```

## Performance Considerations

### Connection Limits

- **Default SSE timeout**: 30 minutes
- **Maximum concurrent connections**: Limited by available memory and threads
- **Heartbeat interval**: 30 seconds (configurable)
- **Automatic cleanup**: Dead connections removed automatically

### Scaling

For high-load scenarios, consider:

1. **Load Balancing**: Use sticky sessions or Redis for session management
2. **Connection Pooling**: Monitor and tune Tomcat thread pools
3. **Memory Management**: Adjust JVM heap size based on connection count
4. **Monitoring**: Use Spring Boot Actuator metrics

### Memory Usage Estimation

Approximate memory per SSE connection: **~50KB**

- 1,000 connections ≈ 50MB
- 10,000 connections ≈ 500MB
- 100,000 connections ≈ 5GB

## Monitoring & Observability

### Health Checks

```bash
# Application health
curl http://localhost:8080/actuator/health

# Connection statistics
curl http://localhost:8080/api/notifications/stats
```

### Metrics

Key metrics to monitor:

- Active SSE connections count
- Failed notification delivery rate
- Memory usage
- Thread pool utilization
- Request response times

### Log Analysis

Important log patterns to monitor:

```bash
# Connection establishment
grep "Created.*SSE connection" logs/imachine-notification.log

# Failed notifications
grep "Failed to send" logs/imachine-notification.log

# Connection cleanup
grep "Removing.*connection" logs/imachine-notification.log
```

## Troubleshooting

### Common Issues

1. **Connections Timing Out**
   - Check network connectivity
   - Verify firewall settings
   - Monitor heartbeat messages

2. **High Memory Usage**
   - Check for connection leaks
   - Monitor connection statistics
   - Tune JVM heap settings

3. **Notifications Not Received**
   - Verify SSE connection is established
   - Check CORS configuration
   - Monitor server logs for errors

### Debug Mode

Enable debug logging:

```yaml
logging:
  level:
    com.imachine.notification: DEBUG
    org.springframework.web.servlet.mvc.method.annotation.SseEmitter: DEBUG
```

## Security Considerations

### Production Deployment

1. **CORS Configuration**: Restrict origins in production
2. **Authentication**: Implement proper authentication/authorization
3. **Rate Limiting**: Add rate limiting to prevent abuse
4. **HTTPS**: Use HTTPS in production
5. **Input Validation**: Validate all incoming data

### Example Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/notifications/stream/**").authenticated()
                .requestMatchers("/api/notifications/send/**").hasRole("DEVICE")
                .anyRequest().permitAll()
            )
            .oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt);
        
        return http.build();
    }
}
```

## Testing Guide

### Unit Testing

```java
@ExtendWith(MockitoExtension.class)
class SSENotificationServiceTest {
    
    @Mock
    private SSEConnectionManager connectionManager;
    
    @Mock
    private ObjectMapper objectMapper;
    
    @InjectMocks
    private SSENotificationService notificationService;
    
    @Test
    void shouldSendNotificationToAll() throws Exception {
        // Given
        var notification = iMachineNotification.create("IMACHINE-001", "Test message", 
            iMachineNotification.NotificationType.INFO);
        when(objectMapper.writeValueAsString(notification)).thenReturn("json");
        
        // When
        notificationService.sendNotificationToAll(notification);
        
        // Then
        verify(connectionManager).broadcastToAll("notification", "json", notification.id());
    }
}
```

### Integration Testing

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class SSEControllerIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @LocalServerPort
    private int port;
    
    @Test
    void shouldCreateSSEConnection() {
        String url = "http://localhost:" + port + "/api/notifications/stream";
        
        // Test SSE connection establishment
        ResponseEntity<String> response = restTemplate.getForEntity(url, String.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getHeaders().getContentType().toString())
            .contains("text/event-stream");
    }
    
    @Test
    void shouldSendTestNotification() {
        String url = "http://localhost:" + port + "/api/notifications/test/alert";
        
        ResponseEntity<Map> response = restTemplate.postForEntity(url, null, Map.class);
        
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().get("status")).isEqualTo("success");
    }
}
```

### Load Testing

Use tools like Apache JMeter or k6 for load testing:

```javascript
// k6 load test script
import { check } from 'k6';
import { SharedArray } from 'k6/data';
import ws from 'k6/ws';

export let options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up to 100 connections
    { duration: '5m', target: 100 }, // Stay at 100 connections
    { duration: '2m', target: 0 },   // Ramp down
  ],
};

export default function () {
  const url = 'ws://localhost:8080/api/notifications/stream';
  
  const response = ws.connect(url, function (socket) {
    socket.on('open', function open() {
      console.log('Connected');
    });
    
    socket.on('message', function message(data) {
      console.log('Received:', data);
    });
    
    socket.on('close', function close() {
      console.log('Disconnected');
    });
  });
  
  check(response, { 'Connected successfully': (r) => r && r.status === 101 });
}
```

## API Documentation

### OpenAPI/Swagger Integration

Add to `build.gradle`:

```gradle
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.2.0'
```

Add configuration:

```java
@Configuration
public class OpenAPIConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("iMachine Notification Service API")
                .version("1.0.0")
                .description("Real-time notification service for iMachine devices"))
            .servers(List.of(
                new Server().url("http://localhost:8080").description("Development server"),
                new Server().url("https://api.imachine.com").description("Production server")
            ));
    }
}
```

Access Swagger UI at: `http://localhost:8080/swagger-ui.html`

## Changelog

### Version 1.0.0 (2024-01-15)

**Added:**
- Initial release of iMachine Notification Service
- Server-Sent Events (SSE) streaming support
- Global and workstation-specific notification channels
- REST API for notification management
- Connection management with automatic cleanup
- Heartbeat system for connection health monitoring
- Docker deployment support
- Comprehensive logging and monitoring
- Unit and integration tests

**Features:**
- Real-time notification broadcasting
- Multi-workstation support
- Production-ready error handling
- Modern Java 17 and Spring Boot 3.2
- Scalable architecture

## FAQ

### Q: How many concurrent connections can the service handle?
**A:** The service can handle thousands of concurrent connections. The exact number depends on your server resources. Each connection uses approximately 50KB of memory.

### Q: What happens if a client disconnects unexpectedly?
**A:** The service automatically detects dead connections through the heartbeat mechanism and removes them to free up resources.

### Q: Can I customize the notification format?
**A:** Yes, you can extend the `iMachineNotification` record or add custom event types through the `sendCustomEvent` method.

### Q: Is the service secure for production use?
**A:** The base implementation includes CORS configuration. For production, add authentication, rate limiting, and HTTPS. See the Security Considerations section.

### Q: How do I scale the service horizontally?
**A:** Use sticky sessions with a load balancer or implement a Redis-backed session store for multi-instance deployments.

### Q: Can I integrate with message queues like RabbitMQ or Kafka?
**A:** Yes, you can add message queue consumers that call the notification service APIs when messages are received.

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a Pull Request

### Development Guidelines

- Follow Spring Boot conventions
- Add unit tests for new features
- Update documentation
- Use Java 17 features where appropriate
- Maintain backward compatibility

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:

- Create an issue in the repository
- Check the troubleshooting section
- Review application logs
- Consult the FAQ section

## Acknowledgments

- Spring Boot team for the excellent framework
- Contributors to the Server-Sent Events specification
- iMachine device integration team

---

**Built with ❤️ using Spring Boot 3.2 and Java 17**
