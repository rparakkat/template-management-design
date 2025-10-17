                mapping.getTargetField(), e.getMessage()));
            return null;
        }
    }
    
    private Object applyConditionalMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformationLog log) {
        
        try {
            // Evaluate condition
            StandardEvaluationContext context = new StandardEvaluationContext(instance.getData());
            Expression condition = expressionParser.parseExpression(mapping.getCondition());
            
            Boolean conditionResult = condition.getValue(context, Boolean.class);
            
            if (Boolean.TRUE.equals(conditionResult)) {
                // Use 'then' value
                return applyDirectMapping(
                    FieldMapping.builder()
                        .sourceField(mapping.getThenField())
                        .targetField(mapping.getTargetField())
                        .transformationType("DIRECT")
                        .build(),
                    instance,
                    log
                );
            } else {
                // Use 'else' value
                return applyDirectMapping(
                    FieldMapping.builder()
                        .sourceField(mapping.getElseField())
                        .targetField(mapping.getTargetField())
                        .transformationType("DIRECT")
                        .build(),
                    instance,
                    log
                );
            }
        } catch (Exception e) {
            log.addError(String.format("Failed conditional mapping for %s: %s", 
                mapping.getTargetField(), e.getMessage()));
            return null;
        }
    }
    
    private Map<String, Object> applyPostProcessing(
            Map<String, Object> data,
            List<PostProcessingStep> steps,
            TemplateInstance instance,
            TransformationLog log) {
        
        for (PostProcessingStep step : steps) {
            log.addInfo("Applying post-processing: " + step.getStep());
            
            data = switch (step.getStep()) {
                case "ENRICH_FROM_EXTERNAL" -> enrichFromExternal(data, step, log);
                case "CALCULATE_TAX" -> calculateTax(data, step, log);
                case "FORMAT_CURRENCY" -> formatCurrency(data, step, log);
                case "VALIDATE_BUSINESS_RULES" -> validateBusinessRules(data, step, log);
                default -> {
                    log.addWarning("Unknown post-processing step: " + step.getStep());
                    yield data;
                }
            };
        }
        
        return data;
    }
    
    private Map<String, Object> enrichFromExternal(
            Map<String, Object> data,
            PostProcessingStep step,
            TransformationLog log) {
        
        try {
            String system = (String) step.getConfig().get("system");
            String endpoint = (String) step.getConfig().get("endpoint");
            
            Map<String, Object> enrichedData = integrationService.enrich(system, endpoint, data);
            data.putAll(enrichedData);
            
            log.addInfo("Enriched data from " + system);
        } catch (Exception e) {
            log.addWarning("Failed to enrich from external: " + e.getMessage());
        }
        
        return data;
    }
    
    private Map<String, Object> calculateTax(
            Map<String, Object> data,
            PostProcessingStep step,
            TransformationLog log) {
        
        try {
            Double taxRate = (Double) step.getConfig().get("taxRate");
            Double subtotal = (Double) data.get("subtotal");
            
            if (subtotal != null && taxRate != null) {
                Double tax = subtotal * taxRate;
                Double total = subtotal + tax;
                
                data.put("tax", tax);
                data.put("total", total);
                
                log.addInfo(String.format("Calculated tax: %.2f (rate: %.2f%%)", 
                    tax, taxRate * 100));
            }
        } catch (Exception e) {
            log.addWarning("Failed to calculate tax: " + e.getMessage());
        }
        
        return data;
    }
    
    private Map<String, Object> formatCurrency(
            Map<String, Object> data,
            PostProcessingStep step,
            TransformationLog log) {
        
        // Format numeric values as currency
        List<String> currencyFields = (List<String>) step.getConfig().get("fields");
        String currencyCode = (String) data.getOrDefault("currency", "USD");
        
        for (String field : currencyFields) {
            Object value = data.get(field);
            if (value instanceof Number) {
                data.put(field + "Formatted", 
                    String.format("%s %.2f", currencyCode, ((Number) value).doubleValue()));
            }
        }
        
        return data;
    }
    
    private Map<String, Object> validateBusinessRules(
            Map<String, Object> data,
            PostProcessingStep step,
            TransformationLog log) {
        
        List<Map<String, Object>> rules = (List<Map<String, Object>>) step.getConfig().get("rules");
        List<String> violations = new ArrayList<>();
        
        for (Map<String, Object> rule : rules) {
            String expression = (String) rule.get("expression");
            String errorMessage = (String) rule.get("errorMessage");
            
            try {
                StandardEvaluationContext context = new StandardEvaluationContext(data);
                Expression expr = expressionParser.parseExpression(expression);
                Boolean result = expr.getValue(context, Boolean.class);
                
                if (!Boolean.TRUE.equals(result)) {
                    violations.add(errorMessage);
                    log.addWarning("Business rule violation: " + errorMessage);
                }
            } catch (Exception e) {
                log.addError("Failed to evaluate rule: " + e.getMessage());
            }
        }
        
        if (!violations.isEmpty()) {
            data.put("businessRuleViolations", violations);
        }
        
        return data;
    }
    
    private ValidationResult validateAgainstSchema(
            Map<String, Object> data,
            CanonicalModel model) {
        
        // Use JSON Schema validator
        // Implementation depends on JSON Schema library
        // Example with everit-json-schema:
        
        ValidationResult result = new ValidationResult();
        result.setValid(true);
        result.setErrors(new ArrayList<>());
        result.setWarnings(new ArrayList<>());
        
        // Validate required fields
        Map<String, Object> schema = model.getSchema();
        List<String> required = (List<String>) 
            ((Map<String, Object>) schema.get("properties")).get("required");
        
        if (required != null) {
            for (String field : required) {
                if (!data.containsKey(field) || data.get(field) == null) {
                    result.setValid(false);
                    result.getErrors().add("Required field missing: " + field);
                }
            }
        }
        
        // Apply custom validation rules
        for (ValidationRule rule : model.getValidationRules()) {
            try {
                StandardEvaluationContext context = new StandardEvaluationContext(data);
                Expression expr = expressionParser.parseExpression(rule.getExpression());
                Boolean ruleResult = expr.getValue(context, Boolean.class);
                
                if (!Boolean.TRUE.equals(ruleResult)) {
                    result.setValid(false);
                    result.getErrors().add(rule.getErrorMessage());
                }
            } catch (Exception e) {
                result.getWarnings().add(
                    "Failed to validate rule: " + rule.getName() + " - " + e.getMessage());
            }
        }
        
        return result;
    }
    
    private void setNestedField(Map<String, Object> target, String path, Object value) {
        String[] parts = path.split("\\.");
        Map<String, Object> current = target;
        
        for (int i = 0; i < parts.length - 1; i++) {
            String part = parts[i];
            
            // Handle array notation
            if (part.contains("[")) {
                String fieldName = part.substring(0, part.indexOf('['));
                // Create array if needed
                if (!current.containsKey(fieldName)) {
                    current.put(fieldName, new ArrayList<>());
                }
                // For simplicity, not handling array index here
                current = (Map<String, Object>) 
                    ((List<?>) current.get(fieldName)).get(0);
            } else {
                if (!current.containsKey(part)) {
                    current.put(part, new HashMap<String, Object>());
                }
                current = (Map<String, Object>) current.get(part);
            }
        }
        
        current.put(parts[parts.length - 1], value);
    }
}

// Supporting classes
@Data
class TransformationLog {
    private List<LogEntry> entries = new ArrayList<>();
    
    public void addInfo(String message) {
        entries.add(new LogEntry("INFO", message, LocalDateTime.now()));
    }
    
    public void addWarning(String message) {
        entries.add(new LogEntry("WARNING", message, LocalDateTime.now()));
    }
    
    public void addError(String message) {
        entries.add(new LogEntry("ERROR", message, LocalDateTime.now()));
    }
}

@Data
@AllArgsConstructor
class LogEntry {
    private String level;
    private String message;
    private LocalDateTime timestamp;
}
```

---

## 12. Security Implementation Examples

### 12.1 Field-Level Encryption

```java
package com.example.templatestore.security;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.util.Base64;

@Component
public class FieldEncryptionService {
    
    @Value("${encryption.key}")
    private String encryptionKey;
    
    private static final String ALGORITHM = "AES";
    
    public String encrypt(String value) {
        try {
            SecretKeySpec keySpec = new SecretKeySpec(
                encryptionKey.getBytes(), ALGORITHM);
            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.ENCRYPT_MODE, keySpec);
            
            byte[] encrypted = cipher.doFinal(value.getBytes());
            return Base64.getEncoder().encodeToString(encrypted);
        } catch (Exception e) {
            throw new RuntimeException("Encryption failed", e);
        }
    }
    
    public String decrypt(String encryptedValue) {
        try {
            SecretKeySpec keySpec = new SecretKeySpec(
                encryptionKey.getBytes(), ALGORITHM);
            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, keySpec);
            
            byte[] decoded = Base64.getDecoder().decode(encryptedValue);
            byte[] decrypted = cipher.doFinal(decoded);
            return new String(decrypted);
        } catch (Exception e) {
            throw new RuntimeException("Decryption failed", e);
        }
    }
}

// Usage in entity converter
@Component
public class TemplateInstanceConverter implements AttributeConverter<Map<String, Object>, String> {
    
    @Autowired
    private FieldEncryptionService encryptionService;
    
    @Autowired
    private ObjectMapper objectMapper;
    
    @Override
    public String convertToDatabaseColumn(Map<String, Object> data) {
        try {
            // Encrypt sensitive fields
            Map<String, Object> encryptedData = new HashMap<>(data);
            
            if (data.containsKey("ssn")) {
                encryptedData.put("ssn", 
                    encryptionService.encrypt(data.get("ssn").toString()));
            }
            if (data.containsKey("creditCard")) {
                encryptedData.put("creditCard", 
                    encryptionService.encrypt(data.get("creditCard").toString()));
            }
            
            return objectMapper.writeValueAsString(encryptedData);
        } catch (Exception e) {
            throw new RuntimeException("Failed to convert data", e);
        }
    }
    
    @Override
    public Map<String, Object> convertToEntityAttribute(String dbData) {
        try {
            Map<String, Object> data = objectMapper.readValue(
                dbData, new TypeReference<Map<String, Object>>() {});
            
            // Decrypt sensitive fields
            if (data.containsKey("ssn")) {
                data.put("ssn", 
                    encryptionService.decrypt(data.get("ssn").toString()));
            }
            if (data.containsKey("creditCard")) {
                data.put("creditCard", 
                    encryptionService.decrypt(data.get("creditCard").toString()));
            }
            
            return data;
        } catch (Exception e) {
            throw new RuntimeException("Failed to convert data", e);
        }
    }
}
```

### 12.2 Row-Level Security

```java
package com.example.templatestore.security;

import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

@Component
public class DataAccessSecurityService {
    
    /**
     * Add security filters to query based on user permissions
     */
    public Criteria applySecurityFilters(Criteria criteria, String entityType) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        if (auth == null || !auth.isAuthenticated()) {
            throw new SecurityException("User not authenticated");
        }
        
        UserDetails user = (UserDetails) auth.getPrincipal();
        
        // Admin can see everything
        if (hasRole(auth, "ADMIN")) {
            return criteria;
        }
        
        // Department-based filtering
        String department = user.getDepartment();
        if (department != null) {
            criteria.and("department").is(department);
        }
        
        // Owner-based filtering for non-admins
        if ("TEMPLATE_INSTANCE".equals(entityType)) {
            criteria.orOperator(
                Criteria.where("createdBy").is(user.getEmail()),
                Criteria.where("assignedTo").is(user.getEmail()),
                Criteria.where("approvers").in(user.getEmail())
            );
        }
        
        return criteria;
    }
    
    /**
     * Check if user can access specific resource
     */
    public boolean canAccessResource(String resourceType, String resourceId, String operation) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        
        if (hasRole(auth, "ADMIN")) {
            return true;
        }
        
        // Implement resource-specific access control
        return switch (resourceType) {
            case "TEMPLATE" -> canAccessTemplate(resourceId, operation, auth);
            case "INSTANCE" -> canAccessInstance(resourceId, operation, auth);
            case "CANONICAL_MODEL" -> hasRole(auth, "SYSTEM_INTEGRATOR");
            default -> false;
        };
    }
    
    private boolean canAccessTemplate(String templateId, String operation, Authentication auth) {
        // Implementation
        return true;
    }
    
    private boolean canAccessInstance(String instanceId, String operation, Authentication auth) {
        // Implementation
        return true;
    }
    
    private boolean hasRole(Authentication auth, String role) {
        return auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_" + role));
    }
}
```

---

## 13. Performance Testing Examples

### 13.1 Load Test Script

```java
package com.example.templatestore.performance;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

@SpringBootTest
public class LoadTest {
    
    @Autowired
    private TemplateService templateService;
    
    @Autowired
    private TemplateInstanceService instanceService;
    
    @Test
    public void loadTest_100ConcurrentUsers_CreateInstances() throws Exception {
        int numUsers = 100;
        int instancesPerUser = 10;
        
        ExecutorService executor = Executors.newFixedThreadPool(numUsers);
        CountDownLatch latch = new CountDownLatch(numUsers * instancesPerUser);
        
        AtomicInteger successCount = new AtomicInteger(0);
        AtomicInteger failureCount = new AtomicInteger(0);
        List<Long> responseTimes = new CopyOnWriteArrayList<>();
        
        long startTime = System.currentTimeMillis();
        
        // Simulate concurrent users
        for (int i = 0; i < numUsers; i++) {
            int userId = i;
            executor.submit(() -> {
                for (int j = 0; j < instancesPerUser; j++) {
                    long requestStart = System.currentTimeMillis();
                    
                    try {
                        InstanceCreateRequest request = createTestRequest(userId, j);
                        instanceService.createInstanceFromTemplate(
                            "template-123", request);
                        
                        successCount.incrementAndGet();
                        responseTimes.add(System.currentTimeMillis() - requestStart);
                    } catch (Exception e) {
                        failureCount.incrementAndGet();
                        System.err.println("Request failed: " + e.getMessage());
                    } finally {
                        latch.countDown();
                    }
                }
            });
        }
        
        // Wait for all requests to complete (max 5 minutes)
        boolean completed = latch.await(5, TimeUnit.MINUTES);
        long totalTime = System.currentTimeMillis() - startTime;
        
        executor.shutdown();
        
        // Calculate statistics
        double avgResponseTime = responseTimes.stream()
            .mapToLong(Long::longValue)
            .average()
            .orElse(0.0);
        
        long p95ResponseTime = calculatePercentile(responseTimes, 95);
        long p99ResponseTime = calculatePercentile(responseTimes, 99);
        
        double throughput = (successCount.get() * 1000.0) / totalTime;
        
        // Print results
        System.out.println("\n=== Load Test Results ===");
        System.out.println("Total Requests: " + (numUsers * instancesPerUser));
        System.out.println("Successful: " + successCount.get());
        System.out.println("Failed: " + failureCount.get());
        System.out.println("Total Time: " + totalTime + "ms");
        System.out.println("Throughput: " + String.format("%.2f", throughput) + " req/sec");
        System.out.println("Avg Response Time: " + String.format("%.2f", avgResponseTime) + "ms");
        System.out.println("P95 Response Time: " + p95ResponseTime + "ms");
        System.out.println("P99 Response Time: " + p99ResponseTime + "ms");
        System.out.println("Completed: " + completed);
        
        // Assert performance targets
        assert avgResponseTime < 500 : "Average response time exceeds 500ms";
        assert p95ResponseTime < 1000 : "P95 response time exceeds 1000ms";
        assert throughput > 100 : "Throughput below 100 req/sec";
        assert failureCount.get() < (numUsers * instancesPerUser * 0.01) : 
            "Failure rate exceeds 1%";
    }
    
    private long calculatePercentile(List<Long> values, int percentile) {
        if (values.isEmpty()) return 0;
        
        List<Long> sorted = new ArrayList<>(values);
        sorted.sort(Long::compareTo);
        
        int index = (int) Math.ceil((percentile / 100.0) * sorted.size()) - 1;
        return sorted.get(Math.max(0, Math.min(index, sorted.size() - 1)));
    }
    
    private InstanceCreateRequest createTestRequest(int userId, int instanceNum) {
        return InstanceCreateRequest.builder()
            .instanceType("PURCHASE_ORDER")
            .externalReference("ORDER-" + userId + "-" + instanceNum)
            .processId("order-fulfillment")
            .userId("user-" + userId)
            .businessContext(Map.of(
                "orderValue", 15000.0,
                "region", "US",
                "department", "SALES"
            ))
            .useKnowledgeGraph(false)
            .build();
    }
}
```

---

## 14. Monitoring Dashboard Configuration

### 14.1 Grafana Dashboard JSON

```json
{
  "dashboard": {
    "title": "Template Management System",
    "panels": [
      {
        "title": "Request Rate",
        "targets": [
          {
            "expr": "rate(http_server_requests_seconds_count{application='template-service'}[5m])",
            "legendFormat": "{{method}} {{uri}}"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Response Time (P95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_server_requests_seconds_bucket{application='template-service'}[5m]))",
            "legendFormat": "{{method}} {{uri}}"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Active Templates",
        "targets": [
          {
            "expr": "templates_active{application='template-service'}"
          }
        ],
        "type": "stat"
      },
      {
        "title": "Instance Creation Rate",
        "targets": [
          {
            "expr": "rate(templates_instances_created_total{application='template-service'}[5m])"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Cache Hit Rate",
        "targets": [
          {
            "expr": "rate(cache_gets{result='hit'}[5m]) / rate(cache_gets[5m])"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Database Query Time",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(mongodb_driver_commands_seconds_bucket[5m]))"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Error Rate",
        "targets": [
          {
            "expr": "rate(http_server_requests_seconds_count{status=~'5..'}[5m])"
          }
        ],
        "type": "graph",
        "alert": {
          "conditions": [
            {
              "evaluator": {
                "params": [10],
                "type": "gt"
              }
            }
          ]
        }
      },
      {
        "title": "JVM Memory Usage",
        "targets": [
          {
            "expr": "jvm_memory_used_bytes{application='template-service'} / jvm_memory_max_bytes{application='template-service'}"
          }
        ],
        "type": "graph"
      }
    ]
  }
}
```

---

## 15. Deployment Checklist

### Production Readiness Checklist

```markdown
## Infrastructure
- [ ] MongoDB cluster deployed (3-node replica set minimum)
- [ ] Neo4j cluster deployed for knowledge graph
- [ ] Redis cluster deployed for caching
- [ ] Kafka/RabbitMQ deployed for messaging
- [ ] Load balancer configured
- [ ] CDN configured for static assets
- [ ] Backup strategy implemented and tested
- [ ] Disaster recovery plan documented

## Security
- [ ] SSL/TLS certificates installed
- [ ] OAuth2/JWT authentication configured
- [ ] Role-based access control (RBAC) implemented
- [ ] Field-level encryption enabled for sensitive data
- [ ] API rate limiting configured
- [ ] Security headers configured (CORS, CSP, etc.)
- [ ] Vulnerability scanning completed
- [ ] Penetration testing completed
- [ ] GDPR compliance reviewed

## Monitoring & Observability
- [ ] Prometheus metrics exposed
- [ ] Grafana dashboards configured
- [ ] Log aggregation setup (ELK/EFK)
- [ ] Distributed tracing enabled (Jaeger/Zipkin)
- [ ] Alerts configured for critical metrics
- [ ] On-call rotation established
- [ ] Runbooks documented

## Performance
- [ ] Load testing completed (target: 100K templates/year)
- [ ] Database indexes created and optimized
- [ ] Caching strategy implemented
- [ ] CDN caching configured
- [ ] Connection pooling tuned
- [ ] Query performance validated (< 500ms P95)
- [ ] Auto-scaling policies configured

## Data Management
- [ ] Data retention policies implemented
- [ ] Backup schedule configured (daily minimum)
- [ ] Backup restoration tested
- [ ] Data migration scripts prepared
- [ ] Database sharding strategy defined (if needed)

## API & Integration
- [ ] API documentation published (Swagger/OpenAPI)
- [ ] API versioning strategy implemented
- [ ] Rate limiting configured
- [ ] External system integrations tested
- [ ] Webhook endpoints secured
- [ ] API backward compatibility verified

## Testing
- [ ] Unit test coverage > 80%
- [ ] Integration tests passing
- [ ] End-to-end tests passing
- [ ] Load tests passing
- [ ] Security tests passing
- [ ] User acceptance testing (UAT) completed

## Documentation
- [ ] System architecture documented
- [ ] API documentation published
- [ ] Runbooks created
- [ ] Deployment procedures documented
- [ ] Troubleshooting guides created
- [ ] User manuals published

## Compliance & Legal
- [ ] GDPR compliance verified
- [ ] Data privacy policy published
- [ ] Terms of service published
- [ ] SLA defined and documented
- [ ] Audit logging enabled
- [ ] Compliance reports generated

## Operations
- [ ] CI/CD pipeline configured
- [ ] Blue-green deployment strategy implemented
- [ ] Rollback procedures tested
- [ ] Health check endpoints configured
- [ ] Graceful shutdown implemented
- [ ] Zero-downtime deployment verified
```

---

## Conclusion

This system design provides a comprehensive, scalable, and production-ready template management platform with the following key capabilities:

### Core Features
✅ Dynamic template creation and management
✅ Template instance lifecycle management
✅ Generic UI generation from template definitions
✅ Business process integration via registry
✅ External system integration and lookup
✅ Knowledge graph for intelligent suggestions
✅ Canonical data model transformation

### Technical Strengths
✅ Scalable to 500K-1M templates/year
✅ Multi-layered caching strategy
✅ Optimized database queries with proper indexing
✅ Event-driven architecture
✅ Comprehensive security implementation
✅ Full observability and monitoring

### Enterprise Ready
✅ GDPR compliant
✅ Audit trail for all operations
✅ Role-based access control
✅ Field-level encryption
✅ Disaster recovery ready
✅ Production deployment checklist

This architecture provides a solid foundation that can evolve with business needs while maintaining performance, security, and reliability standards required for enterprise applications.### 11.2 Knowledge Graph Service

```java
package com.example.templatestore.service;

import com.example.templatestore.dto.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.neo4j.driver.Driver;
import org.neo4j.driver.Session;
import org.neo4j.driver.Result;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.stream.Collectors;

@Slf4j
@Service
@RequiredArgsConstructor
public class KnowledgeGraphService {
    
    private final Driver neo4jDriver;
    private final TemplateSectionRepository sectionRepository;
    
    /**
     * Get suggestions for a specific field based on context
     */
    public List<FieldSuggestion> getSuggestionsForField(
            String templateId,
            String sectionId,
            String fieldName,
            Map<String, Object> context) {
        
        log.info("Getting suggestions for field: {} in section: {}", fieldName, sectionId);
        
        try (Session session = neo4jDriver.session()) {
            String query = """
                MATCH (f:Field {id: $fieldId})-[s:SUGGESTS]->(e:Entity)
                WHERE ($hasContext = false OR e.attributes.category = $category)
                  AND ($hasRegion = false OR e.attributes.region = $region)
                OPTIONAL MATCH (e)-[r:RELATED_TO]->(related:Entity)
                WITH e, s, collect({
                    name: related.name,
                    type: related.type,
                    relationship: type(r)
                }) as relatedEntities
                RETURN e.name as value,
                       e.type as entityType,
                       e.attributes as attributes,
                       s.confidence as confidence,
                       s.frequency as frequency,
                       relatedEntities,
                       e.lastUsed as lastUsed
                ORDER BY s.confidence DESC, s.frequency DESC, e.lastUsed DESC
                LIMIT 10
                """;
            
            Map<String, Object> params = new HashMap<>();
            params.put("fieldId", generateFieldId(sectionId, fieldName));
            params.put("hasContext", context.containsKey("category"));
            params.put("category", context.getOrDefault("category", ""));
            params.put("hasRegion", context.containsKey("region"));
            params.put("region", context.getOrDefault("region", ""));
            
            Result result = session.run(query, params);
            
            return result.stream()
                .map(record -> FieldSuggestion.builder()
                    .value(record.get("value").asString())
                    .confidence(record.get("confidence").asDouble())
                    .reasoning(generateReasoning(
                        record.get("frequency").asInt(),
                        record.get("lastUsed").asLocalDateTime()
                    ))
                    .relatedData(record.get("attributes").asMap())
                    .relatedEntities(
                        record.get("relatedEntities").asList(v -> v.asMap())
                    )
                    .build())
                .collect(Collectors.toList());
        }
    }
    
    /**
     * Get pre-populated data for entire template based on context
     */
    public Map<String, Object> getSuggestionsForTemplate(
            String templateId,
            Map<String, Object> businessContext) {
        
        log.info("Getting suggestions for template: {}", templateId);
        
        Map<String, Object> suggestions = new HashMap<>();
        
        // Get all sections and fields
        List<TemplateSection> sections = 
            sectionRepository.findByTemplateIdAndDeletedFalseOrderBySectionNumberAsc(templateId);
        
        sections.forEach(section -> {
            Map<String, Object> sectionData = new HashMap<>();
            
            // Extract fields from section configuration
            List<Map<String, Object>> fields = extractFields(section);
            
            fields.forEach(field -> {
                String fieldName = (String) field.get("name");
                List<FieldSuggestion> fieldSuggestions = getSuggestionsForField(
                    templateId,
                    section.getId(),
                    fieldName,
                    businessContext
                );
                
                // Use top suggestion if confidence is high enough
                if (!fieldSuggestions.isEmpty() && 
                    fieldSuggestions.get(0).getConfidence() > 0.7) {
                    sectionData.put(fieldName, fieldSuggestions.get(0).getValue());
                }
            });
            
            if (!sectionData.isEmpty()) {
                suggestions.put(section.getId(), sectionData);
            }
        });
        
        return suggestions;
    }
    
    /**
     * Learn from completed instance data
     */
    public void learnFromSectionData(
            String templateId,
            String sectionId,
            Map<String, Object> sectionData) {
        
        log.info("Learning from section data: {}", sectionId);
        
        try (Session session = neo4jDriver.session()) {
            sectionData.forEach((fieldName, value) -> {
                if (value != null) {
                    // Create or update entity
                    String entityQuery = """
                        MERGE (e:Entity {name: $value, type: $fieldName})
                        ON CREATE SET e.id = randomUUID(),
                                      e.createdAt = datetime(),
                                      e.usageCount = 1,
                                      e.lastUsed = datetime()
                        ON MATCH SET e.usageCount = e.usageCount + 1,
                                     e.lastUsed = datetime()
                        RETURN e.id as entityId
                        """;
                    
                    Map<String, Object> entityParams = Map.of(
                        "value", value.toString(),
                        "fieldName", fieldName
                    );
                    
                    Result entityResult = session.run(entityQuery, entityParams);
                    String entityId = entityResult.single().get("entityId").asString();
                    
                    // Create or update suggestion relationship
                    String suggestionQuery = """
                        MATCH (f:Field {id: $fieldId})
                        MATCH (e:Entity {id: $entityId})
                        MERGE (f)-[s:SUGGESTS]->(e)
                        ON CREATE SET s.confidence = 0.5,
                                      s.frequency = 1,
                                      s.createdAt = datetime()
                        ON MATCH SET s.frequency = s.frequency + 1,
                                     s.confidence = CASE 
                                         WHEN s.confidence < 0.95 
                                         THEN s.confidence + 0.01
                                         ELSE 0.95
                                     END,
                                     s.lastUpdated = datetime()
                        """;
                    
                    Map<String, Object> suggestionParams = Map.of(
                        "fieldId", generateFieldId(sectionId, fieldName),
                        "entityId", entityId
                    );
                    
                    session.run(suggestionQuery, suggestionParams);
                }
            });
            
            // Learn co-occurrence patterns
            learnCoOccurrences(session, sectionData);
        }
    }
    
    /**
     * Learn entity co-occurrence patterns
     */
    private void learnCoOccurrences(Session session, Map<String, Object> sectionData) {
        List<String> values = sectionData.values().stream()
            .filter(Objects::nonNull)
            .map(Object::toString)
            .collect(Collectors.toList());
        
        // Create relationships between entities that appear together
        for (int i = 0; i < values.size(); i++) {
            for (int j = i + 1; j < values.size(); j++) {
                String query = """
                    MATCH (e1:Entity {name: $value1})
                    MATCH (e2:Entity {name: $value2})
                    MERGE (e1)-[r:CO_OCCURS_WITH]-(e2)
                    ON CREATE SET r.frequency = 1,
                                  r.strength = 0.5
                    ON MATCH SET r.frequency = r.frequency + 1,
                                 r.strength = CASE 
                                     WHEN r.strength < 0.95 
                                     THEN r.strength + 0.05
                                     ELSE 0.95
                                 END
                    """;
                
                Map<String, Object> params = Map.of(
                    "value1", values.get(i),
                    "value2", values.get(j)
                );
                
                session.run(query, params);
            }
        }
    }
    
    /**
     * Get related entities for enrichment
     */
    public List<EntityRelation> getRelatedEntities(
            String entityId,
            String relationType,
            int depth) {
        
        try (Session session = neo4jDriver.session()) {
            String query = """
                MATCH path = (e1:Entity {id: $entityId})-[r:RELATED_TO*1..$depth]-(e2:Entity)
                WHERE ($relationType = '' OR type(r) = $relationType)
                WITH e2, relationships(path) as rels
                RETURN e2.id as id,
                       e2.name as name,
                       e2.type as type,
                       e2.attributes as attributes,
                       [rel IN rels | {type: type(rel), strength: rel.strength}] as relationships
                ORDER BY size(rels) ASC
                LIMIT 20
                """;
            
            Map<String, Object> params = Map.of(
                "entityId", entityId,
                "relationType", relationType,
                "depth", depth
            );
            
            Result result = session.run(query, params);
            
            return result.stream()
                .map(record -> EntityRelation.builder()
                    .id(record.get("id").asString())
                    .name(record.get("name").asString())
                    .type(record.get("type").asString())
                    .attributes(record.get("attributes").asMap())
                    .relationships(record.get("relationships").asList(v -> v.asMap()))
                    .build())
                .collect(Collectors.toList());
        }
    }
    
    /**
     * Initialize knowledge graph from historical data
     */
    public void initializeFromHistoricalData(List<TemplateInstance> instances) {
        log.info("Initializing knowledge graph from {} instances", instances.size());
        
        instances.forEach(instance -> {
            Map<String, Object> data = instance.getData();
            data.forEach((sectionId, sectionData) -> {
                if (sectionData instanceof Map) {
                    learnFromSectionData(
                        instance.getTemplateId(),
                        sectionId,
                        (Map<String, Object>) sectionData
                    );
                }
            });
        });
        
        log.info("Knowledge graph initialization completed");
    }
    
    private String generateFieldId(String sectionId, String fieldName) {
        return sectionId + ":" + fieldName;
    }
    
    private List<Map<String, Object>> extractFields(TemplateSection section) {
        Map<String, Object> config = section.getConfiguration();
        if (config != null && config.containsKey("fields")) {
            return (List<Map<String, Object>>) config.get("fields");
        }
        return List.of();
    }
    
    private String generateReasoning(int frequency, java.time.LocalDateTime lastUsed) {
        return String.format("Used in %d instances, last used %s", 
            frequency, 
            java.time.format.DateTimeFormatter.ISO_LOCAL_DATE.format(lastUsed));
    }
}
```

### 11.3 Template Registry Service

```java
package com.example.templatestore.service;

import com.example.templatestore.dto.*;
import com.example.templatestore.model.*;
import com.example.templatestore.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.expression.Expression;
import org.springframework.expression.ExpressionParser;
import org.springframework.expression.spel.standard.SpelExpressionParser;
import org.springframework.expression.spel.support.StandardEvaluationContext;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.stream.Collectors;

@Slf4j
@Service
@RequiredArgsConstructor
public class TemplateRegistryService {
    
    private final TemplateRegistryRepository registryRepository;
    private final TemplateRepository templateRepository;
    private final ExpressionParser expressionParser = new SpelExpressionParser();
    
    /**
     * Get appropriate template for a process given business context
     */
    public TemplateSelectionResponse getTemplateForProcess(
            String processId,
            Map<String, Object> businessContext) {
        
        log.info("Selecting template for process: {} with context: {}", 
                processId, businessContext);
        
        // Get all registry entries for this process
        List<TemplateRegistry> registryEntries = 
            registryRepository.findByProcessIdAndIsActiveTrue(processId);
        
        if (registryEntries.isEmpty()) {
            throw new TemplateNotFoundException(
                "No templates registered for process: " + processId);
        }
        
        // Sort by priority
        registryEntries.sort(
            Comparator.comparing(TemplateRegistry::getPriority).reversed()
        );
        
        // Find first matching template based on rules
        for (TemplateRegistry entry : registryEntries) {
            if (evaluateApplicabilityRules(entry.getApplicableRules(), businessContext)) {
                Template template = templateRepository
                    .findByIdAndDeletedFalse(entry.getTemplateId())
                    .orElseThrow(() -> new TemplateNotFoundException(entry.getTemplateId()));
                
                return TemplateSelectionResponse.builder()
                    .templateId(template.getId())
                    .templateName(template.getName())
                    .templateType(entry.getTemplateType())
                    .reason(generateSelectionReason(entry, businessContext))
                    .confidence(calculateConfidence(entry, businessContext))
                    .build();
            }
        }
        
        // Fallback to default template if no rules match
        TemplateRegistry defaultEntry = registryEntries.get(0);
        Template template = templateRepository
            .findByIdAndDeletedFalse(defaultEntry.getTemplateId())
            .orElseThrow(() -> new TemplateNotFoundException(defaultEntry.getTemplateId()));
        
        return TemplateSelectionResponse.builder()
            .templateId(template.getId())
            .templateName(template.getName())
            .templateType(defaultEntry.getTemplateType())
            .reason("Default template (no specific rules matched)")
            .confidence(0.5)
            .build();
    }
    
    /**
     * Register template to process mapping
     */
    public TemplateRegistry registerTemplateToProcess(
            TemplateRegistryRequest request) {
        
        log.info("Registering template {} to process {}", 
                request.getTemplateId(), request.getProcessId());
        
        // Validate template exists
        templateRepository.findByIdAndDeletedFalse(request.getTemplateId())
            .orElseThrow(() -> new TemplateNotFoundException(request.getTemplateId()));
        
        // Create registry entry
        TemplateRegistry registry = new TemplateRegistry();
        registry.setProcessId(request.getProcessId());
        registry.setProcessName(request.getProcessName());
        registry.setBusinessCategory(request.getBusinessCategory());
        registry.setTemplateType(request.getTemplateType());
        registry.setTemplateId(request.getTemplateId());
        registry.setApplicableRules(request.getApplicableRules());
        registry.setPriority(request.getPriority());
        registry.setIsActive(true);
        registry.setEffectiveFrom(request.getEffectiveFrom());
        registry.setEffectiveTo(request.getEffectiveTo());
        registry.setFieldMappings(request.getFieldMappings());
        
        return registryRepository.save(registry);
    }
    
    /**
     * Evaluate applicability rules against business context
     */
    private boolean evaluateApplicabilityRules(
            List<DecisionRule> rules,
            Map<String, Object> context) {
        
        if (rules == null || rules.isEmpty()) {
            return true; // No rules means always applicable
        }
        
        StandardEvaluationContext evalContext = new StandardEvaluationContext(context);
        
        boolean result = true;
        String currentLogicalOp = "AND";
        
        for (DecisionRule rule : rules) {
            boolean ruleResult = evaluateRule(rule, context, evalContext);
            
            if ("OR".equals(currentLogicalOp)) {
                result = result || ruleResult;
            } else {
                result = result && ruleResult;
            }
            
            currentLogicalOp = rule.getLogicalOperator() != null ? 
                rule.getLogicalOperator() : "AND";
        }
        
        return result;
    }
    
    /**
     * Evaluate single decision rule
     */
    private boolean evaluateRule(
            DecisionRule rule,
            Map<String, Object> context,
            StandardEvaluationContext evalContext) {
        
        Object fieldValue = context.get(rule.getField());
        Object ruleValue = rule.getValue();
        
        if (fieldValue == null) {
            return false;
        }
        
        return switch (rule.getOperator()) {
            case "EQUALS" -> fieldValue.equals(ruleValue);
            case "NOT_EQUALS" -> !fieldValue.equals(ruleValue);
            case "GREATER_THAN" -> compareNumeric(fieldValue, ruleValue) > 0;
            case "LESS_THAN" -> compareNumeric(fieldValue, ruleValue) < 0;
            case "GREATER_THAN_OR_EQUAL" -> compareNumeric(fieldValue, ruleValue) >= 0;
            case "LESS_THAN_OR_EQUAL" -> compareNumeric(fieldValue, ruleValue) <= 0;
            case "IN" -> {
                if (ruleValue instanceof List) {
                    yield ((List<?>) ruleValue).contains(fieldValue);
                }
                yield false;
            }
            case "CONTAINS" -> fieldValue.toString().contains(ruleValue.toString());
            case "MATCHES" -> fieldValue.toString().matches(ruleValue.toString());
            case "EXPRESSION" -> {
                // Use SpEL for complex expressions
                Expression expression = expressionParser.parseExpression(ruleValue.toString());
                yield Boolean.TRUE.equals(expression.getValue(evalContext, Boolean.class));
            }
            default -> false;
        };
    }
    
    private int compareNumeric(Object val1, Object val2) {
        double d1 = Double.parseDouble(val1.toString());
        double d2 = Double.parseDouble(val2.toString());
        return Double.compare(d1, d2);
    }
    
    private String generateSelectionReason(
            TemplateRegistry entry,
            Map<String, Object> context) {
        
        if (entry.getApplicableRules().isEmpty()) {
            return "Default template for this process";
        }
        
        List<String> matchedRules = entry.getApplicableRules().stream()
            .filter(rule -> evaluateRule(rule, context, new StandardEvaluationContext(context)))
            .map(rule -> String.format("%s %s %s", 
                rule.getField(), 
                rule.getOperator(), 
                rule.getValue()))
            .collect(Collectors.toList());
        
        return "Matched rules: " + String.join(", ", matchedRules);
    }
    
    private double calculateConfidence(
            TemplateRegistry entry,
            Map<String, Object> context) {
        
        if (entry.getApplicableRules().isEmpty()) {
            return 0.7; // Default confidence
        }
        
        long matchedRules = entry.getApplicableRules().stream()
            .filter(rule -> evaluateRule(rule, context, new StandardEvaluationContext(context)))
            .count();
        
        return (double) matchedRules / entry.getApplicableRules().size();
    }
    
    /**
     * Get all templates for a process
     */
    public List<TemplateRegistryResponse> getTemplatesForProcess(String processId) {
        List<TemplateRegistry> registries = 
            registryRepository.findByProcessIdAndIsActiveTrue(processId);
        
        return registries.stream()
            .map(this::toResponse)
            .collect(Collectors.toList());
    }
    
    private TemplateRegistryResponse toResponse(TemplateRegistry registry) {
        return TemplateRegistryResponse.builder()
            .id(registry.getId())
            .processId(registry.getProcessId())
            .processName(registry.getProcessName())
            .templateType(registry.getTemplateType())
            .templateId(registry.getTemplateId())
            .priority(registry.getPriority())
            .isActive(registry.getIsActive())
            .build();
    }
}
```

### 11.4 Canonical Transform Service

```java
package com.example.templatestore.service;

import com.example.templatestore.dto.*;
import com.example.templatestore.model.*;
import com.example.templatestore.repository.*;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.jayway.jsonpath.JsonPath;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.expression.Expression;
import org.springframework.expression.ExpressionParser;
import org.springframework.expression.spel.standard.SpelExpressionParser;
import org.springframework.expression.spel.support.StandardEvaluationContext;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.stream.Collectors;

@Slf4j
@Service
@RequiredArgsConstructor
public class CanonicalTransformService {
    
    private final TransformMappingRepository mappingRepository;
    private final TemplateInstanceRepository instanceRepository;
    private final CanonicalModelRepository canonicalRepository;
    private final ExternalSystemIntegrationService integrationService;
    private final ObjectMapper objectMapper;
    private final ExpressionParser expressionParser = new SpelExpressionParser();
    
    /**
     * Transform template instance to canonical model
     */
    public TransformationResult transformToCanonical(
            String instanceId,
            String targetModelId,
            TransformOptions options) {
        
        log.info("Transforming instance {} to canonical model {}", 
                instanceId, targetModelId);
        
        // Get instance
        TemplateInstance instance = instanceRepository
            .findByIdAndDeletedFalse(instanceId)
            .orElseThrow(() -> new InstanceNotFoundException(instanceId));
        
        // Get transformation mapping
        TransformMapping mapping = mappingRepository
            .findByTemplateTypeAndCanonicalModelIdAndIsActiveTrue(
                instance.getInstanceType(), 
                targetModelId
            )
            .orElseThrow(() -> new TransformMappingNotFoundException(
                instance.getInstanceType(), targetModelId));
        
        // Get canonical model schema
        CanonicalModel canonicalModel = canonicalRepository
            .findByModelIdAndIsActiveTrue(targetModelId)
            .orElseThrow(() -> new CanonicalModelNotFoundException(targetModelId));
        
        // Start transformation
        TransformationLog log = new TransformationLog();
        Map<String, Object> canonicalData = new HashMap<>();
        
        try {
            // Apply field mappings
            for (FieldMapping fieldMapping : mapping.getFieldMappings()) {
                Object transformedValue = applyFieldMapping(
                    fieldMapping, 
                    instance, 
                    options,
                    log
                );
                
                if (transformedValue != null) {
                    setNestedField(canonicalData, fieldMapping.getTargetField(), transformedValue);
                }
            }
            
            // Apply post-processing steps
            if (options.isApplyPostProcessing()) {
                canonicalData = applyPostProcessing(
                    canonicalData,
                    mapping.getPostProcessing(),
                    instance,
                    log
                );
            }
            
            // Validate against schema
            ValidationResult validationResult = null;
            if (options.isValidate()) {
                validationResult = validateAgainstSchema(
                    canonicalData,
                    canonicalModel
                );
            }
            
            // Update instance
            instance.setTransformedToCanonical(true);
            instance.setCanonicalModelId(targetModelId);
            instance.setTransformedAt(java.time.LocalDateTime.now());
            instanceRepository.save(instance);
            
            return TransformationResult.builder()
                .success(true)
                .canonicalData(canonicalData)
                .transformationLog(log.getEntries())
                .validationResult(validationResult)
                .build();
            
        } catch (Exception e) {
            log.error("Transformation failed", e);
            log.addError("Transformation failed: " + e.getMessage());
            
            return TransformationResult.builder()
                .success(false)
                .error(e.getMessage())
                .transformationLog(log.getEntries())
                .build();
        }
    }
    
    /**
     * Apply single field mapping
     */
    private Object applyFieldMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformOptions options,
            TransformationLog log) {
        
        log.addInfo(String.format("Mapping %s to %s", 
            mapping.getSourceField(), mapping.getTargetField()));
        
        return switch (mapping.getTransformationType()) {
            case "DIRECT" -> applyDirectMapping(mapping, instance, log);
            case "COMPUTED" -> applyComputedMapping(mapping, instance, log);
            case "LOOKUP" -> applyLookupMapping(mapping, instance, options, log);
            case "AGGREGATE" -> applyAggregateMapping(mapping, instance, log);
            case "CONDITIONAL" -> applyConditionalMapping(mapping, instance, log);
            default -> {
                log.addWarning("Unknown transformation type: " + mapping.getTransformationType());
                yield null;
            }
        };
    }
    
    private Object applyDirectMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformationLog log) {
        
        try {
            // Use JSONPath to extract value
            String jsonData = objectMapper.writeValueAsString(instance.getData());
            Object value = JsonPath.read(jsonData, "$." + mapping.getSourceField());
            
            log.addInfo(String.format("Direct mapping: %s = %s", 
                mapping.getTargetField(), value));
            
            return value;
        } catch (Exception e) {
            log.addError(String.format("Failed to extract %s: %s", 
                mapping.getSourceField(), e.getMessage()));
            return null;
        }
    }
    
    private Object applyComputedMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformationLog log) {
        
        try {
            // Extract source values
            Map<String, Object> variables = new HashMap<>();
            
            if (mapping.getSourceField() instanceof List) {
                List<String> sourceFields = (List<String>) mapping.getSourceField();
                String jsonData = objectMapper.writeValueAsString(instance.getData());
                
                for (String field : sourceFields) {
                    Object value = JsonPath.read(jsonData, "$." + field);
                    variables.put(field.replaceAll("[\\[\\]\\.]", "_"), value);
                }
            }
            
            // Evaluate expression
            StandardEvaluationContext context = new StandardEvaluationContext();
            variables.forEach(context::setVariable);
            
            Expression expression = expressionParser.parseExpression(mapping.getExpression());
            Object result = expression.getValue(context);
            
            log.addInfo(String.format("Computed mapping: %s = %s (expression: %s)", 
                mapping.getTargetField(), result, mapping.getExpression()));
            
            return result;
        } catch (Exception e) {
            log.addError(String.format("Failed to compute %s: %s", 
                mapping.getTargetField(), e.getMessage()));
            return null;
        }
    }
    
    private Object applyLookupMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformOptions options,
            TransformationLog log) {
        
        if (!options.isEnrichFromExternal()) {
            log.addInfo("Skipping lookup (enrichment disabled)");
            return null;
        }
        
        try {
            // Extract lookup key
            String jsonData = objectMapper.writeValueAsString(instance.getData());
            Object lookupKey = JsonPath.read(jsonData, "$." + mapping.getSourceField());
            
            // Perform lookup
            Map<String, Object> lookupConfig = mapping.getLookupConfig();
            String source = (String) lookupConfig.get("source");
            String endpoint = (String) lookupConfig.get("endpoint");
            
            endpoint = endpoint.replace("{" + mapping.getSourceField() + "}", lookupKey.toString());
            
            Object enrichedData = integrationService.lookup(source, endpoint);
            
            log.addInfo(String.format("Lookup mapping: %s = enriched data from %s", 
                mapping.getTargetField(), source));
            
            return enrichedData;
        } catch (Exception e) {
            log.addError(String.format("Failed to lookup %s: %s", 
                mapping.getTargetField(), e.getMessage()));
            return null;
        }
    }
    
    private Object applyAggregateMapping(
            FieldMapping mapping,
            TemplateInstance instance,
            TransformationLog log) {
        
        try {
            // Extract array of values
            String jsonData = objectMapper.writeValueAsString(instance.getData());
            List<Object> values = JsonPath.read(jsonData, "$." + mapping.getSourceField());
            
            // Apply aggregation function
            Object result = switch (mapping.getExpression().toUpperCase()) {
                case "SUM" -> values.stream()
                    .mapToDouble(v -> Double.parseDouble(v.toString()))
                    .sum();
                case "AVG" -> values.stream()
                    .mapToDouble(v -> Double.parseDouble(v.toString()))
                    .average()
                    .orElse(0.0);
                case "MIN" -> values.stream()
                    .mapToDouble(v -> Double.parseDouble(v.toString()))
                    .min()
                    .orElse(0.0);
                case "MAX" -> values.stream()
                    .mapToDouble(v -> Double.parseDouble(v.toString()))
                    .max()
                    .orElse(0.0);
                case "COUNT" -> values.size();
                default -> null;
            };
            
            log.addInfo(String.format("Aggregate mapping: %s = %s (%s)", 
                mapping.getTargetField(), result, mapping.getExpression()));
            
            return result;
        } catch (Exception e) {
            log.addError(String.format("Failed to aggregate %s: %s", 
                mapping.getTargetField(), e.getMessage()));
            return null;
        # Template Management System - System Design Document

## Executive Summary

This document outlines the architecture for an enterprise-grade Template Management System that supports dynamic template creation, instance management, business process integration, and canonical data transformation.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Components](#core-components)
3. [Extended Features](#extended-features)
4. [Data Flow](#data-flow)
5. [API Specifications](#api-specifications)
6. [Deployment Architecture](#deployment-architecture)
7. [Security & Compliance](#security-compliance)
8. [Scalability Considerations](#scalability-considerations)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Presentation Layer                          │
├─────────────────────────────────────────────────────────────────────┤
│  Generic Template UI  │  Admin Console  │  Process Portal  │  APIs  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
┌───────────────────────────────────┼─────────────────────────────────┐
│                      Application Layer                               │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌─────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │
│  │ Template Service│  │ Instance Service │  │ Registry Service  │  │
│  │  - Templates    │  │  - Instances     │  │  - Process Map    │  │
│  │  - Sections     │  │  - Validation    │  │  - Type Registry  │  │
│  │  - Versioning   │  │  - Lifecycle     │  │  - Integration    │  │
│  └─────────────────┘  └──────────────────┘  └───────────────────┘  │
│                                                                       │
│  ┌─────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │
│  │Knowledge Graph  │  │ Transform Service│  │  Event Service    │  │
│  │  - Entities     │  │  - Canonical     │  │  - Pub/Sub        │  │
│  │  - Relations    │  │  - Mapping       │  │  - Workflow       │  │
│  │  - Suggestions  │  │  - Validation    │  │  - Notifications  │  │
│  └─────────────────┘  └──────────────────┘  └───────────────────┘  │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
                                    │
┌───────────────────────────────────┼─────────────────────────────────┐
│                         Data Layer                                    │
├──────────────────────────────────────────────────────────────────────┤
│  MongoDB        │  Neo4j/Graph DB  │  Redis Cache  │  Event Store   │
│  - Templates    │  - Knowledge     │  - Sessions   │  - Audit Trail │
│  - Sections     │  - Relations     │  - Temp Data  │  - Events      │
│  - Instances    │  - Entities      │               │                │
└───────────────────────────────────────────────────────────────────────┘
                                    │
┌───────────────────────────────────┼─────────────────────────────────┐
│                    Integration Layer                                 │
├──────────────────────────────────────────────────────────────────────┤
│  External Systems │  Data Lakes  │  BI/Analytics  │  Notification   │
│  - ERP           │  - Warehouse │  - Reporting   │  - Email/SMS    │
│  - CRM           │  - Archives  │  - Dashboards  │  - Webhooks     │
└───────────────────────────────────────────────────────────────────────┘
```

### 1.2 Component Interaction Flow

```
User Request → API Gateway → Service Layer → Data Layer → Integration Layer
     ↑                                ↓
     └──────── Response ←─────────────┘
```

---

## 2. Core Components

### 2.1 Template Service (Existing)

**Responsibilities:**
- Template CRUD operations
- Section management
- Version control
- Template cloning
- Soft deletes

**Key Entities:**
```java
Template {
  id, name, category, status, version
  sections[], metadata, configuration
  createdBy, updatedAt, sectionCount
}

TemplateSection {
  id, templateId, sectionNumber, title
  content, sectionType, isRequired
  metadata, configuration
}
```

### 2.2 Template Instance Service (NEW)

**Purpose:** Manage actual instances created from templates

**Key Entities:**
```java
TemplateInstance {
  id, templateId, instanceType
  externalReference, status  // DRAFT, IN_PROGRESS, COMPLETED, SUBMITTED
  processId, businessContext
  data: Map<String, Object>  // Actual filled data
  validationErrors[]
  createdBy, assignedTo
  completedAt, submittedAt
}

InstanceSection {
  id, instanceId, sectionId
  templateSectionId
  data: Map<String, Object>
  status, validationState
  filledBy, filledAt
}
```

**Operations:**
```java
// Create instance from template
POST /api/v1/instances/from-template/{templateId}
{
  "externalReference": "ORDER-12345",
  "processId": "order-fulfillment",
  "businessContext": {...}
}

// Update instance data
PUT /api/v1/instances/{instanceId}/sections/{sectionId}
{
  "data": {...},
  "status": "COMPLETED"
}

// Submit instance for processing
POST /api/v1/instances/{instanceId}/submit

// Get instance by external reference
GET /api/v1/instances/by-reference/{externalRef}
```

### 2.3 Template Registry Service (NEW)

**Purpose:** Map templates to business processes and provide lookup capabilities

**Key Entities:**
```java
TemplateRegistry {
  id, processId, processName
  templateType, templateId
  businessCategory
  applicableRules[]  // Conditions when to use
  priority, isActive
  effectiveFrom, effectiveTo
}

ProcessMapping {
  processId, processName
  requiredTemplates[]
  optionalTemplates[]
  templateSequence
  decisionRules[]
}

IntegrationRegistry {
  systemId, systemName
  templateTypes[]
  referenceField  // Field to map external ref
  lookupEndpoint
  transformationRules
}
```

**Operations:**
```java
// Register template for process
POST /api/v1/registry/process-mapping
{
  "processId": "order-fulfillment",
  "processName": "Order Fulfillment Process",
  "templateType": "PURCHASE_ORDER",
  "templateId": "template-123",
  "applicableRules": [
    {"field": "orderValue", "operator": ">", "value": 10000}
  ]
}

// Get template by process and context
GET /api/v1/registry/template-for-process
?processId=order-fulfillment
&context={"orderValue": 15000, "region": "US"}

// Get template instance by external reference
GET /api/v1/registry/lookup
?externalSystem=ERP
&referenceId=ORDER-12345
&templateType=PURCHASE_ORDER

// List all templates for a process
GET /api/v1/registry/process/{processId}/templates
```

### 2.4 Knowledge Graph Service (NEW)

**Purpose:** Store and retrieve pre-populated data suggestions

**Technology:** Neo4j or Amazon Neptune

**Key Entities:**
```java
Entity {
  id, type, name
  attributes: Map<String, Object>
  metadata
}

Relationship {
  id, type
  sourceEntity, targetEntity
  properties
  strength, confidence
}

TemplateSuggestion {
  templateId, sectionId
  fieldName, suggestedValue
  sourceEntities[]
  confidence, reasoning
}
```

**Graph Schema:**
```
(Template)-[:HAS_SECTION]->(Section)
(Section)-[:REQUIRES_DATA]->(DataField)
(DataField)-[:SUGGESTS]->(Entity)
(Entity)-[:RELATED_TO]->(Entity)
(Entity)-[:USED_IN_CONTEXT]->(BusinessProcess)
(User)-[:HAS_PREFERENCE]->(Entity)
(Instance)-[:POPULATED_WITH]->(Entity)
```

**Operations:**
```java
// Get suggestions for a field
GET /api/v1/knowledge/suggest
?templateId=template-123
&sectionId=section-456
&fieldName=supplier
&context={"category": "electronics", "region": "US"}

Response:
{
  "suggestions": [
    {
      "value": "TechSupplier Inc",
      "confidence": 0.95,
      "reasoning": "Used in 90% of similar orders",
      "relatedData": {
        "address": "123 Tech Street",
        "contactPerson": "John Doe"
      }
    }
  ]
}

// Learn from completed instance
POST /api/v1/knowledge/learn
{
  "instanceId": "instance-789",
  "templateId": "template-123",
  "learningData": [...]
}

// Get related entities
GET /api/v1/knowledge/related-entities
?entityId=entity-123
&relationType=SUPPLIER_OF
&depth=2
```

### 2.5 Canonical Transform Service (NEW)

**Purpose:** Transform completed template data to canonical business models

**Key Entities:**
```java
CanonicalModel {
  modelId, modelName, version
  businessDomain  // ORDER, CUSTOMER, PRODUCT
  schema: JSONSchema
  validationRules[]
}

TransformMapping {
  id, templateType
  canonicalModelId
  fieldMappings[]
  transformationRules[]
  postProcessing[]
}

TransformationRule {
  sourceField, targetField
  transformationType  // DIRECT, COMPUTED, LOOKUP, AGGREGATE
  expression, parameters
  validations[]
}
```

**Transformation Types:**
```java
// Direct mapping
{
  "sourceField": "instance.sections[0].data.customerName",
  "targetField": "order.customer.name",
  "transformationType": "DIRECT"
}

// Computed mapping
{
  "sourceField": ["instance.sections[1].data.quantity", 
                  "instance.sections[1].data.unitPrice"],
  "targetField": "order.lineItems[].totalAmount",
  "transformationType": "COMPUTED",
  "expression": "quantity * unitPrice"
}

// Lookup mapping
{
  "sourceField": "instance.sections[0].data.customerId",
  "targetField": "order.customer",
  "transformationType": "LOOKUP",
  "lookupSource": "CUSTOMER_SERVICE",
  "lookupEndpoint": "/customers/{customerId}"
}

// Aggregate mapping
{
  "sourceField": "instance.sections[].data.lineItems[]",
  "targetField": "order.totalAmount",
  "transformationType": "AGGREGATE",
  "expression": "SUM(lineItems[].totalAmount)"
}
```

**Operations:**
```java
// Transform instance to canonical model
POST /api/v1/transform/to-canonical
{
  "instanceId": "instance-789",
  "targetModel": "ORDER_V2",
  "options": {
    "validate": true,
    "enrichFromExternal": true
  }
}

Response:
{
  "canonicalData": {
    "orderId": "ORD-12345",
    "customer": {...},
    "lineItems": [...],
    "totalAmount": 15000.00
  },
  "transformationLog": [...],
  "validationResults": {...}
}

// Register transformation mapping
POST /api/v1/transform/mappings
{
  "templateType": "PURCHASE_ORDER",
  "canonicalModelId": "ORDER_V2",
  "fieldMappings": [...]
}

// Validate transformation
POST /api/v1/transform/validate
{
  "instanceId": "instance-789",
  "targetModel": "ORDER_V2"
}
```

---

## 3. Extended Features

### 3.1 Generic Template UI

**Purpose:** Dynamic UI generation from template definitions

**Architecture:**
```
┌──────────────────────────────────────────────┐
│         Generic Template UI Engine           │
├──────────────────────────────────────────────┤
│                                              │
│  ┌────────────┐  ┌─────────────┐           │
│  │ Template   │  │ UI Builder  │           │
│  │ Renderer   │  │ Component   │           │
│  └────────────┘  └─────────────┘           │
│                                              │
│  ┌────────────┐  ┌─────────────┐           │
│  │ Validation │  │ State Mgmt  │           │
│  │ Engine     │  │ (React/Vue) │           │
│  └────────────┘  └─────────────┘           │
│                                              │
│  ┌────────────┐  ┌─────────────┐           │
│  │ Auto-save  │  │ Suggestions │           │
│  │ Manager    │  │ Widget      │           │
│  └────────────┘  └─────────────┘           │
│                                              │
└──────────────────────────────────────────────┘
```

**UI Configuration Schema:**
```json
{
  "templateId": "template-123",
  "uiConfig": {
    "layout": "WIZARD | SINGLE_PAGE | TABBED",
    "theme": "corporate",
    "sections": [
      {
        "sectionId": "section-1",
        "title": "Customer Information",
        "order": 1,
        "fields": [
          {
            "fieldName": "customerName",
            "label": "Customer Name",
            "type": "TEXT",
            "required": true,
            "validation": {
              "minLength": 3,
              "maxLength": 100,
              "pattern": "^[A-Za-z\\s]+$"
            },
            "uiProps": {
              "placeholder": "Enter customer name",
              "helpText": "Legal name of the customer",
              "autoComplete": true,
              "suggestionSource": "KNOWLEDGE_GRAPH"
            }
          },
          {
            "fieldName": "orderDate",
            "label": "Order Date",
            "type": "DATE",
            "required": true,
            "uiProps": {
              "minDate": "TODAY",
              "maxDate": "TODAY+30"
            }
          },
          {
            "fieldName": "items",
            "label": "Order Items",
            "type": "ARRAY",
            "itemType": "OBJECT",
            "fields": [
              {
                "fieldName": "productId",
                "type": "AUTOCOMPLETE",
                "lookupSource": "PRODUCT_CATALOG"
              },
              {
                "fieldName": "quantity",
                "type": "NUMBER",
                "validation": {"min": 1}
              }
            ],
            "uiProps": {
              "addButtonLabel": "Add Item",
              "allowReorder": true,
              "minItems": 1
            }
          }
        ]
      }
    ],
    "navigation": {
      "showProgress": true,
      "allowSkipSections": false,
      "saveButton": "Save Draft",
      "submitButton": "Submit for Approval"
    }
  }
}
```

**React Component Structure:**
```jsx
<TemplateRenderer
  templateId="template-123"
  instanceId="instance-789"
  mode="EDIT"
  onSave={handleSave}
  onSubmit={handleSubmit}
>
  <SectionRenderer
    section={section}
    data={sectionData}
    onChange={handleChange}
  >
    <FieldRenderer
      field={field}
      value={value}
      suggestions={suggestions}
      validation={validation}
    />
  </SectionRenderer>
</TemplateRenderer>
```

**Key Features:**
1. **Dynamic Field Rendering** - Based on field type
2. **Real-time Validation** - Client and server-side
3. **Auto-suggestions** - From knowledge graph
4. **Auto-save** - Periodic saves to prevent data loss
5. **Conditional Fields** - Show/hide based on other values
6. **Multi-language Support** - i18n for labels and messages
7. **Accessibility** - WCAG 2.1 compliant
8. **Responsive Design** - Mobile, tablet, desktop

### 3.2 Business Process Integration

**Process Registry Structure:**
```java
@Document(collection = "business_processes")
public class BusinessProcess {
    private String processId;
    private String processName;
    private String category;
    private List<ProcessStep> steps;
    private Map<String, TemplateRequirement> templateRequirements;
    private List<IntegrationPoint> integrations;
    private WorkflowDefinition workflow;
}

@Data
public class TemplateRequirement {
    private String templateType;
    private boolean required;
    private int sequence;
    private List<DecisionRule> applicabilityRules;
    private Map<String, String> fieldMappings;
}

@Data
public class DecisionRule {
    private String field;
    private String operator; // EQUALS, GREATER_THAN, CONTAINS
    private Object value;
    private String logicalOperator; // AND, OR
}
```

**Example Process Configuration:**
```json
{
  "processId": "order-fulfillment",
  "processName": "Order Fulfillment Process",
  "category": "PROCUREMENT",
  "steps": [
    {
      "stepId": "order-creation",
      "stepName": "Create Order",
      "templates": [
        {
          "templateType": "PURCHASE_ORDER",
          "required": true,
          "sequence": 1,
          "applicabilityRules": [
            {
              "field": "orderValue",
              "operator": "GREATER_THAN",
              "value": 1000
            }
          ]
        },
        {
          "templateType": "VENDOR_APPROVAL",
          "required": true,
          "sequence": 2,
          "applicabilityRules": [
            {
              "field": "isNewVendor",
              "operator": "EQUALS",
              "value": true
            }
          ]
        }
      ],
      "nextSteps": ["approval", "payment"],
      "integrations": [
        {
          "systemId": "ERP_SYSTEM",
          "action": "CREATE_ORDER",
          "triggerOn": "STEP_COMPLETE"
        }
      ]
    }
  ]
}
```

### 3.3 External System Integration

**Integration Registry:**
```java
@Document(collection = "integration_registry")
public class SystemIntegration {
    private String systemId;
    private String systemName;
    private SystemType type; // ERP, CRM, WMS, etc.
    private ConnectionConfig connection;
    private List<EntityMapping> entityMappings;
    private List<SyncRule> syncRules;
}

@Data
public class EntityMapping {
    private String templateType;
    private String externalEntity;
    private String referenceField;
    private List<FieldMapping> fieldMappings;
    private SyncStrategy syncStrategy;
}

@Data
public class SyncStrategy {
    private SyncDirection direction; // PULL, PUSH, BIDIRECTIONAL
    private SyncTrigger trigger; // REALTIME, SCHEDULED, MANUAL
    private ConflictResolution conflictResolution;
}
```

**Lookup API Design:**
```java
// Lookup instance by external reference
@GetMapping("/api/v1/integrations/lookup")
public ResponseEntity<TemplateInstance> lookupByExternalReference(
    @RequestParam String systemId,
    @RequestParam String referenceId,
    @RequestParam(required = false) String templateType
) {
    // 1. Get integration config for system
    SystemIntegration integration = 
        integrationRegistry.findBySystemId(systemId);
    
    // 2. Find template instances matching criteria
    List<TemplateInstance> instances = 
        instanceService.findByExternalReference(
            systemId, referenceId, templateType
        );
    
    // 3. Enrich with external data if needed
    if (integration.getSyncStrategy().isEnrichOnLookup()) {
        externalSystemService.enrichInstance(instances, systemId);
    }
    
    return ResponseEntity.ok(instances.get(0));
}

// Create instance from external system
@PostMapping("/api/v1/integrations/{systemId}/create-instance")
public ResponseEntity<TemplateInstance> createFromExternal(
    @PathVariable String systemId,
    @RequestBody ExternalEntityData externalData
) {
    // 1. Determine template type from external entity
    String templateType = 
        integrationRegistry.getTemplateTypeForEntity(
            systemId, externalData.getEntityType()
        );
    
    // 2. Get appropriate template
    Template template = 
        registryService.getTemplateForType(templateType);
    
    // 3. Map external data to template fields
    Map<String, Object> mappedData = 
        transformService.mapExternalToTemplate(
            systemId, externalData, template
        );
    
    // 4. Create instance with pre-populated data
    TemplateInstance instance = 
        instanceService.createInstanceFromTemplate(
            template.getId(), 
            externalData.getReference(),
            mappedData
        );
    
    return ResponseEntity.ok(instance);
}
```

---

## 4. Data Flow

### 4.1 Template Instance Creation Flow

```
┌────────┐     ┌─────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  User  │────>│   UI    │────>│ Instance │────>│Knowledge │────>│  Data    │
│        │     │ Engine  │     │ Service  │     │  Graph   │     │  Store   │
└────────┘     └─────────┘     └──────────┘     └──────────┘     └──────────┘
     │              │                │                 │               │
     │ 1.Select     │                │                 │               │
     │   Template   │                │                 │               │
     │─────────────>│                │                 │               │
     │              │ 2.Get Template │                 │               │
     │              │   Metadata     │                 │               │
     │              │───────────────>│                 │               │
     │              │                │                 │               │
     │              │                │ 3.Get           │               │
     │              │                │   Suggestions   │               │
     │              │                │────────────────>│               │
     │              │                │                 │               │
     │              │ 4.Render UI    │                 │               │
     │              │   with Pre-    │                 │               │
     │              │   filled Data  │                 │               │
     │<──────────────────────────────│                 │               │
     │              │                │                 │               │
     │ 5.Fill Data  │                │                 │               │
     │─────────────>│                │                 │               │
     │              │ 6.Save         │                 │               │
     │              │   Instance     │                 │               │
     │              │───────────────>│                 │               │
     │              │                │ 7.Persist       │               │
     │              │                │────────────────────────────────>│
```

### 4.2 Completed Template to Canonical Model Flow

```
┌──────────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐    ┌──────────┐
│Instance  │───>│Transform │───>│Validation │───>│Canonical │───>│External  │
│Complete  │    │Service   │    │Engine     │    │Model     │    │System    │
└──────────┘    └──────────┘    └───────────┘    └──────────┘    └──────────┘
     │                │               │                │               │
     │ 1.Submit       │               │                │               │
     │───────────────>│               │                │               │
     │                │ 2.Get         │                │               │
     │                │   Transform   │                │               │
     │                │   Mapping     │                │               │
     │                │───────────────│                │               │
     │                │               │                │               │
     │                │ 3.Apply       │                │               │
     │                │   Transform   │                │               │
     │                │   Rules       │                │               │
     │                │───────────────│                │               │
     │                │               │ 4.Validate    │               │
     │                │               │   Against     │               │
     │                │               │   Schema      │               │
     │                │               │──────────────>│               │
     │                │               │                │               │
     │                │               │                │ 5.Enrich &   │
     │                │               │                │   Push Data  │
     │                │               │                │──────────────>│
     │                │               │                │               │
     │                │<─────────── 6.Acknowledge ───────────────────│
```

### 4.3 Knowledge Graph Learning Flow

```
User fills template → Instance saved → Extract entities & relationships
                                                     ↓
                                              Update graph
                                                     ↓
                                              Calculate patterns
                                                     ↓
                                              Generate suggestions
                                                     ↓
                                              Next user benefits
```

---

## 5. API Specifications

### 5.1 Template Instance APIs

```yaml
/api/v1/instances:
  post:
    summary: Create new template instance
    requestBody:
      {
        "templateId": "template-123",
        "externalReference": "ORDER-12345",
        "processId": "order-fulfillment",
        "businessContext": {...}
      }
    responses:
      201: TemplateInstance created

  get:
    summary: List instances with filters
    parameters:
      - templateId
      - status
      - createdBy
      - page, size
    responses:
      200: Paginated list of instances

/api/v1/instances/{instanceId}:
  get:
    summary: Get instance by ID
  put:
    summary: Update instance metadata
  delete:
    summary: Delete instance (soft)

/api/v1/instances/{instanceId}/sections/{sectionId}:
  put:
    summary: Update section data
    requestBody:
      {
        "data": {...},
        "status": "COMPLETED"
      }

/api/v1/instances/{instanceId}/submit:
  post:
    summary: Submit instance for processing
    responses:
      200: Instance submitted, transformation initiated

/api/v1/instances/by-reference:
  get:
    summary: Lookup instance by external reference
    parameters:
      - systemId
      - referenceId
      - templateType
```

### 5.2 Registry APIs

```yaml
/api/v1/registry/process-mapping:
  post:
    summary: Register template to process
  get:
    summary: List all process mappings

/api/v1/registry/template-for-process:
  get:
    summary: Get template for process and context
    parameters:
      - processId
      - context (JSON)
    response:
      {
        "templateId": "template-123",
        "templateType": "PURCHASE_ORDER",
        "reason": "Matches rule: orderValue > 10000"
      }

/api/v1/registry/integrations:
  post:
    summary: Register external system integration
  get:
    summary: List integrations

/api/v1/registry/integrations/{systemId}/lookup:
  get:
    summary: Lookup by external reference
```

### 5.3 Knowledge Graph APIs

```yaml
/api/v1/knowledge/suggest:
  get:
    summary: Get suggestions for field
    parameters:
      - templateId
      - sectionId
      - fieldName
      - context
    response:
      {
        "suggestions": [
          {
            "value": "TechSupplier Inc",
            "confidence": 0.95,
            "reasoning": "...",
            "relatedData": {...}
          }
        ]
      }

/api/v1/knowledge/entities:
  post:
    summary: Create entity
  get:
    summary: Search entities

/api/v1/knowledge/relationships:
  post:
    summary: Create relationship
  get:
    summary: Query relationships

/api/v1/knowledge/learn:
  post:
    summary: Learn from completed instance
```

### 5.4 Transform APIs

```yaml
/api/v1/transform/to-canonical:
  post:
    summary: Transform instance to canonical model
    requestBody:
      {
        "instanceId": "instance-789",
        "targetModel": "ORDER_V2",
        "options": {
          "validate": true,
          "enrichFromExternal": true
        }
      }
    response:
      {
        "canonicalData": {...},
        "transformationLog": [...],
        "validationResults": {...}
      }

/api/v1/transform/mappings:
  post:
    summary: Register transformation mapping
  get:
    summary: List mappings

/api/v1/transform/validate:
  post:
    summary: Validate transformation without executing
```

---

## 6. Deployment Architecture

### 6.1 Microservices Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer / API Gateway            │
│                    (Kong / AWS API Gateway)                 │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼────────────────────┐
        │                     │                    │
   ┌────▼─────┐         ┌────▼──────┐      ┌─────▼────┐
   │ Template │         │ Instance  │      │ Registry │
   │ Service  │         │ Service   │      │ Service  │
   │          │         │           │      │          │
   │ • Spring │         │ • Spring  │      │ • Spring │
   │ • MongoDB│         │ • MongoDB │      │ • MongoDB│
   │ • Redis  │         │ • Redis   │      │ • Redis  │
   └──────────┘         └───────────┘      └──────────┘
        │                     │                    │
        └─────────────────────┼────────────────────┘
                              │
        ┌─────────────────────┼────────────────────┐
        │                     │                    │
   ┌────▼────────┐     ┌─────▼────────┐    ┌─────▼────────┐
   │ Knowledge   │     │ Transform    │    │   Event      │
   │ Graph       │     │ Service      │    │   Service    │
   │ Service     │     │              │    │              │
   │ • Neo4j     │     │ • Spring     │    │ • Kafka      │
   │ • Redis     │     │ • Validator  │    │ • RabbitMQ   │
   └─────────────┘     └──────────────┘    └──────────────┘
        │                     │                    │
        └─────────────────────┼────────────────────┘
                              │
                   ┌──────────▼──────────┐
                   │   Shared Services   │
                   │                     │
                   │ • Auth Service      │
                   │ • Audit Service     │
                   │ • Notification Svc  │
                   └─────────────────────┘
```

### 6.2 Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: template-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: template-service
  template:
    metadata:
      labels:
        app: template-service
    spec:
      containers:
      - name: template-service
        image: template-service:1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_DATA_MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: connection-string
        - name: REDIS_HOST
          value: redis-service
        - name: KAFKA_BOOTSTRAP_SERVERS
          value: kafka-service:9092
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 20
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: template-service
spec:
  selector:
    app: template-service
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: template-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: template-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 6.3 Infrastructure Components

**Database Layer:**
```yaml
# MongoDB Cluster (Primary Data Store)
MongoDB:
  deployment: ReplicaSet (3 nodes)
  storage: 500GB SSD per node
  backups: Daily incremental, Weekly full
  retention: 30 days

# Neo4j (Knowledge Graph)
Neo4j:
  deployment: Causal Cluster (3 core, 2 read replicas)
  storage: 200GB SSD
  backups: Daily
  retention: 14 days

# Redis (Cache & Session Store)
Redis:
  deployment: Cluster mode (6 nodes)
  storage: 50GB memory
  persistence: RDB + AOF
  eviction: allkeys-lru
```

**Message Queue:**
```yaml
# Kafka (Event Streaming)
Kafka:
  deployment: 3 brokers
  topics:
    - template.events
    - instance.events
    - transform.events
    - integration.events
  retention: 7 days
  partitions: 10 per topic

# RabbitMQ (Task Queue)
RabbitMQ:
  deployment: 3 nodes cluster
  queues:
    - transform-queue
    - notification-queue
    - integration-queue
```

---

## 7. Security & Compliance

### 7.1 Authentication & Authorization

**Architecture:**
```
┌─────────────────────────────────────────────────────┐
│                  API Gateway                         │
│  ┌───────────────────────────────────────────────┐  │
│  │         OAuth 2.0 / JWT Authentication        │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│              Authorization Service                   │
│  ┌──────────────────────────────────────────────┐  │
│  │  Role-Based Access Control (RBAC)            │  │
│  │  - Template Admin                             │  │
│  │  - Template Creator                           │  │
│  │  - Instance User                              │  │
│  │  - Process Manager                            │  │
│  │  - System Integrator                          │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │  Attribute-Based Access Control (ABAC)       │  │
│  │  - Department-based access                    │  │
│  │  - Process-based access                       │  │
│  │  - Data classification level                  │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**Security Configuration:**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/templates/**")
                    .hasAnyRole("TEMPLATE_ADMIN", "TEMPLATE_CREATOR")
                .requestMatchers(HttpMethod.POST, "/api/v1/instances/**")
                    .hasAnyRole("INSTANCE_USER", "PROCESS_MANAGER")
                .requestMatchers("/api/v1/registry/**")
                    .hasRole("ADMIN")
                .requestMatchers("/api/v1/knowledge/**")
                    .hasAnyRole("ADMIN", "DATA_SCIENTIST")
                .requestMatchers("/api/v1/transform/**")
                    .hasAnyRole("ADMIN", "SYSTEM_INTEGRATOR")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            );
        
        return http.build();
    }
}

// Method-level security
@Service
public class TemplateService {
    
    @PreAuthorize("hasRole('TEMPLATE_ADMIN') or " +
                  "@templateSecurityService.isOwner(#id, authentication)")
    public void deleteTemplate(String id) {
        // ...
    }
    
    @PreAuthorize("@templateSecurityService.canAccessTemplate(#id, authentication)")
    public Template getTemplate(String id) {
        // ...
    }
}
```

### 7.2 Data Encryption

**Encryption at Rest:**
```java
@Configuration
public class MongoEncryptionConfig {
    
    @Bean
    public MongoClient mongoClient() {
        // Configure field-level encryption
        Map<String, Map<String, Object>> schemaMap = new HashMap<>();
        
        // Encrypt sensitive fields
        schemaMap.put("template_instances", Map.of(
            "bsonType", "object",
            "encryptMetadata", Map.of(
                "keyId", "/keyAltName",
                "algorithm", "AEAD_AES_256_CBC_HMAC_SHA_512-Random"
            ),
            "properties", Map.of(
                "data", Map.of(
                    "encrypt", Map.of(
                        "bsonType", "object",
                        "algorithm", "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic"
                    )
                )
            )
        ));
        
        AutoEncryptionSettings autoEncryptionSettings = 
            AutoEncryptionSettings.builder()
                .keyVaultNamespace("encryption.__keyVault")
                .kmsProviders(getKmsProviders())
                .schemaMap(schemaMap)
                .build();
        
        return MongoClients.create(
            MongoClientSettings.builder()
                .autoEncryptionSettings(autoEncryptionSettings)
                .build()
        );
    }
}
```

**Encryption in Transit:**
```yaml
# All connections use TLS 1.3
server:
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: ${KEY_STORE_PASSWORD}
    key-store-type: PKCS12
    key-alias: template-service
  
spring:
  data:
    mongodb:
      uri: mongodb+srv://...?ssl=true&sslInvalidHostNameAllowed=false
```

### 7.3 Audit Trail

**Audit Event Model:**
```java
@Document(collection = "audit_events")
@Data
public class AuditEvent {
    @Id
    private String id;
    
    private String eventType; // CREATE, UPDATE, DELETE, VIEW, SUBMIT
    private String entityType; // TEMPLATE, INSTANCE, SECTION
    private String entityId;
    
    private String userId;
    private String userName;
    private String ipAddress;
    private String userAgent;
    
    private LocalDateTime timestamp;
    
    private Map<String, Object> beforeState;
    private Map<String, Object> afterState;
    private Map<String, Object> changes;
    
    private String reason; // Optional justification
    private Map<String, Object> context;
}

// Audit Aspect
@Aspect
@Component
public class AuditAspect {
    
    @Autowired
    private AuditService auditService;
    
    @Around("@annotation(Audited)")
    public Object auditMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        // Capture before state
        Object[] args = joinPoint.getArgs();
        Object beforeState = captureState(args);
        
        // Execute method
        Object result = joinPoint.proceed();
        
        // Capture after state
        Object afterState = captureState(result);
        
        // Log audit event
        auditService.logEvent(
            joinPoint.getSignature().getName(),
            beforeState,
            afterState
        );
        
        return result;
    }
}

// Usage
@Audited
@Transactional
public Template updateTemplate(String id, TemplateRequest request) {
    // Implementation
}
```

### 7.4 Compliance Features

**GDPR Compliance:**
```java
// Data Subject Access Request (DSAR)
@Service
public class GdprService {
    
    public UserDataExport exportUserData(String userId) {
        return UserDataExport.builder()
            .templates(templateService.findByCreatedBy(userId))
            .instances(instanceService.findByCreatedBy(userId))
            .auditEvents(auditService.findByUserId(userId))
            .build();
    }
    
    public void anonymizeUserData(String userId) {
        // Anonymize personal data while preserving analytics
        templateService.anonymizeUser(userId);
        instanceService.anonymizeUser(userId);
        auditService.anonymizeUser(userId);
    }
    
    public void deleteUserData(String userId) {
        // Complete data deletion
        templateService.deleteByUser(userId);
        instanceService.deleteByUser(userId);
        auditService.deleteByUser(userId);
    }
}

// Data retention policies
@Scheduled(cron = "0 0 2 * * *") // Daily at 2 AM
public void enforceRetentionPolicies() {
    LocalDateTime cutoffDate = LocalDateTime.now().minusDays(365);
    
    // Archive old instances
    List<TemplateInstance> oldInstances = 
        instanceRepository.findCompletedBefore(cutoffDate);
    
    archiveService.archive(oldInstances);
    instanceRepository.deleteAll(oldInstances);
}
```

---

## 8. Scalability Considerations

### 8.1 Horizontal Scaling Strategy

**Service Scaling:**
```yaml
Service          | Min Replicas | Max Replicas | Scale Trigger
-----------------------------------------------------------------
Template Service |      3       |      10      | CPU > 70%
Instance Service |      5       |      20      | CPU > 70%, Queue depth > 1000
Registry Service |      2       |       5      | CPU > 60%
Knowledge Graph  |      2       |       8      | Memory > 80%, Query latency > 500ms
Transform Service|      3       |      15      | Queue depth > 500
```

**Database Scaling:**
```yaml
# MongoDB Sharding Strategy
sh.enableSharding("template_store")

# Shard templates by category (range-based)
sh.shardCollection(
  "template_store.templates",
  { "category": 1, "_id": 1 }
)

# Shard instances by hash of templateId (hash-based)
sh.shardCollection(
  "template_store.template_instances",
  { "templateId": "hashed" }
)

# Shard sections co-located with template
sh.shardCollection(
  "template_store.template_sections",
  { "templateId": 1, "sectionNumber": 1 }
)

# Configure zones for data locality
sh.addShardTag("shard0000", "US_EAST")
sh.addShardTag("shard0001", "EU_WEST")
sh.addTagRange(
  "template_store.templates",
  { "category": "US_ORDERS", "_id": MinKey },
  { "category": "US_ORDERS", "_id": MaxKey },
  "US_EAST"
)
```

### 8.2 Caching Strategy

**Multi-level Cache:**
```
┌──────────────────────────────────────────────────┐
│         L1 Cache (In-Memory / Caffeine)          │
│  - Template metadata (5 min TTL)                 │
│  - User sessions (30 min TTL)                    │
│  - Frequently accessed data                      │
└──────────────────────────────────────────────────┘
                      │
┌──────────────────────────────────────────────────┐
│         L2 Cache (Redis Cluster)                 │
│  - Templates (30 min TTL)                        │
│  - Template sections (15 min TTL)                │
│  - Knowledge graph suggestions (1 hour TTL)      │
│  - Transform mappings (1 hour TTL)               │
└──────────────────────────────────────────────────┘
                      │
┌──────────────────────────────────────────────────┐
│         L3 - Database (MongoDB)                  │
│  - Persistent storage                            │
│  - Full data set                                 │
└──────────────────────────────────────────────────┘
```

**Cache Implementation:**
```java
@Configuration
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration
            .defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeKeysWith(
                RedisSerializationContext.SerializationPair
                    .fromSerializer(new StringRedisSerializer())
            )
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair
                    .fromSerializer(new GenericJackson2JsonRedisSerializer())
            );
        
        Map<String, RedisCacheConfiguration> cacheConfigurations = new HashMap<>();
        
        // Different TTLs for different caches
        cacheConfigurations.put("templates", 
            config.entryTtl(Duration.ofMinutes(30)));
        cacheConfigurations.put("template-details", 
            config.entryTtl(Duration.ofMinutes(15)));
        cacheConfigurations.put("sections", 
            config.entryTtl(Duration.ofMinutes(15)));
        cacheConfigurations.put("knowledge-suggestions", 
            config.entryTtl(Duration.ofHours(1)));
        
        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .withInitialCacheConfigurations(cacheConfigurations)
            .build();
    }
}

// Cache warming on startup
@Component
public class CacheWarmer implements ApplicationRunner {
    
    @Autowired
    private TemplateService templateService;
    
    @Override
    public void run(ApplicationArguments args) {
        log.info("Warming up cache...");
        
        // Pre-load frequently accessed templates
        List<Template> popularTemplates = 
            templateService.findMostUsedTemplates(100);
        
        popularTemplates.forEach(template -> 
            templateService.findById(template.getId())
        );
        
        log.info("Cache warming completed");
    }
}
```

### 8.3 Performance Optimization

**Query Optimization:**
```java
// Use projection to fetch only needed fields
@Query(value = "{'status': 'ACTIVE'}", 
       fields = "{'id': 1, 'name': 1, 'category': 1, 'sectionCount': 1}")
List<TemplateSummary> findActiveTemplateSummaries();

// Use aggregation for complex queries
@Aggregation(pipeline = {
    "{ $match: { 'status': 'ACTIVE', 'deleted': false } }",
    "{ $lookup: { " +
    "    from: 'template_sections', " +
    "    localField: '_id', " +
    "    foreignField: 'templateId', " +
    "    as: 'sections' " +
    "  } }",
    "{ $addFields: { 'sectionCount': { $size: '$sections' } } }",
    "{ $project: { 'sections': 0 } }",
    "{ $sort: { 'updatedAt': -1 } }",
    "{ $limit: 100 }"
})
List<Template> findActiveTemplatesWithCounts();

// Batch operations
@Transactional
public void updateMultipleSections(List<SectionUpdate> updates) {
    // Group by templateId to minimize queries
    Map<String, List<SectionUpdate>> grouped = 
        updates.stream()
            .collect(Collectors.groupingBy(SectionUpdate::getTemplateId));
    
    grouped.forEach((templateId, sectionUpdates) -> {
        List<TemplateSection> sections = 
            sectionRepository.findByTemplateId(templateId);
        
        // Update in memory
        sections.forEach(section -> {
            sectionUpdates.stream()
                .filter(u -> u.getSectionId().equals(section.getId()))
                .findFirst()
                .ifPresent(update -> applyUpdate(section, update));
        });
        
        // Single batch save
        sectionRepository.saveAll(sections);
    });
}
```

**Connection Pooling:**
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/template_store
      # Connection pool settings
      max-connection-pool-size: 200
      min-connection-pool-size: 50
      max-connection-idle-time: 60000
      max-connection-life-time: 300000
      server-selection-timeout: 30000
      
  redis:
    lettuce:
      pool:
        max-active: 100
        max-idle: 50
        min-idle: 10
        max-wait: 1000ms
```

### 8.4 Monitoring & Observability

**Metrics Collection:**
```java
@Configuration
public class MetricsConfig {
    
    @Bean
    public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config().commonTags(
            "application", "template-service",
            "environment", environment
        );
    }
}

@Service
public class TemplateService {
    
    private final Counter templateCreatedCounter;
    private final Timer templateCreateTimer;
    private final Gauge activeTemplatesGauge;
    
    public TemplateService(MeterRegistry registry) {
        this.templateCreatedCounter = Counter.builder("templates.created")
            .description("Number of templates created")
            .tag("type", "counter")
            .register(registry);
        
        this.templateCreateTimer = Timer.builder("templates.create.time")
            .description("Time to create template")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(registry);
        
        this.activeTemplatesGauge = Gauge.builder("templates.active", this,
            service -> service.countActiveTemplates())
            .description("Number of active templates")
            .register(registry);
    }
    
    @Timed(value = "template.create", percentiles = {0.5, 0.95, 0.99})
    public Template createTemplate(TemplateRequest request) {
        return templateCreateTimer.record(() -> {
            Template template = doCreate(request);
            templateCreatedCounter.increment();
            return template;
        });
    }
}
```

**Logging Strategy:**
```java
// Structured logging with MDC
@Component
public class RequestLoggingFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) 
            throws ServletException, IOException {
        
        String requestId = UUID.randomUUID().toString();
        MDC.put("requestId", requestId);
        MDC.put("userId", extractUserId(request));
        MDC.put("ipAddress", request.getRemoteAddr());
        
        try {
            log.info("Request: {} {}", request.getMethod(), request.getRequestURI());
            filterChain.doFilter(request, response);
            log.info("Response: {} - Status: {}", 
                request.getRequestURI(), response.getStatus());
        } finally {
            MDC.clear();
        }
    }
}

// Log aggregation with ELK/EFK stack
logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%X{requestId}] [%X{userId}] %-5level %logger{36} - %msg%n"
  level:
    com.example.templatestore: DEBUG
    org.springframework.data.mongodb: INFO
```

**Distributed Tracing:**
```yaml
# OpenTelemetry / Jaeger configuration
management:
  tracing:
    sampling:
      probability: 1.0
  zipkin:
    tracing:
      endpoint: http://jaeger:9411/api/v2/spans

# Trace important operations
@Service
public class TemplateService {
    
    @NewSpan("createTemplate")
    public Template createTemplate(TemplateRequest request) {
        Span span = Span.current();
        span.setAttribute("template.name", request.getName());
        span.setAttribute("template.category", request.getCategory());
        
        // Implementation
        span.addEvent("Template validated");
        // ...
        span.addEvent("Template saved");
        
        return template;
    }
}
```

**Health Checks:**
```java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Autowired
    private TemplateRepository templateRepository;
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    @Override
    public Health health() {
        Health.Builder builder = new Health.Builder();
        
        try {
            // Check MongoDB
            templateRepository.count();
            builder.withDetail("mongodb", "UP");
            
            // Check Redis
            redisTemplate.opsForValue().get("health-check");
            builder.withDetail("redis", "UP");
            
            // Check business metrics
            long activeTemplates = templateRepository.countByStatus("ACTIVE");
            builder.withDetail("activeTemplates", activeTemplates);
            
            if (activeTemplates > 0) {
                builder.up();
            } else {
                builder.down().withDetail("reason", "No active templates");
            }
            
        } catch (Exception e) {
            builder.down().withException(e);
        }
        
        return builder.build();
    }
}
```

---

## 9. Implementation Roadmap

### Phase 1: Foundation (Months 1-3)
- ✅ Core Template Service (Completed)
- ✅ Template Section Service (Completed)
- ✅ Basic CRUD APIs (Completed)
- ✅ MongoDB integration (Completed)
- 🔲 Template Instance Service
- 🔲 Basic UI renderer
- 🔲 Authentication & Authorization
- 🔲 Basic audit logging

**Deliverables:**
- Working template management system
- Ability to create and manage instances
- Basic UI for template creation

### Phase 2: Registry & Integration (Months 4-6)
- 🔲 Template Registry Service
- 🔲 Process mapping engine
- 🔲 External system integration framework
- 🔲 Lookup APIs
- 🔲 Generic Template UI (full features)
- 🔲 Advanced caching layer
- 🔲 Performance optimizations

**Deliverables:**
- Business process integration
- External system connectors
- Production-ready UI
- Performance benchmarks met

### Phase 3: Intelligence & Transformation (Months 7-9)
- 🔲 Knowledge Graph Service
- 🔲 Entity extraction pipeline
- 🔲 Suggestion engine
- 🔲 Transform Service
- 🔲 Canonical model mappings
- 🔲 Data validation engine
- 🔲 Machine learning for suggestions

**Deliverables:**
- Intelligent auto-suggestions
- Canonical data transformation
- Learning from historical data

### Phase 4: Enterprise Features (Months 10-12)
- 🔲 Advanced workflow engine
- 🔲 Approval workflows
- 🔲 Complex business rules
- 🔲 Advanced analytics & reporting
- 🔲 Multi-tenancy support
- 🔲 Compliance certifications (SOC2, ISO)
- 🔲 Disaster recovery setup

**Deliverables:**
- Enterprise-grade features
- Compliance readiness
- Full production deployment

---

## 10. Database Schema Details

### 10.1 MongoDB Collections

**templates Collection:**
```javascript
{
  _id: ObjectId("..."),
  name: "Purchase Order Template",
  description: "Standard purchase order for procurement",
  category: "PROCUREMENT",
  version: "2.0",
  status: "ACTIVE",
  department: "FINANCE",
  tags: ["procurement", "finance", "order"],
  
  // Denormalized for quick access
  sectionCount: 5,
  
  // Flexible metadata
  metadata: {
    author: "john.doe@company.com",
    approver: "jane.smith@company.com",
    costCenter: "CC-1234",
    complianceLevel: "HIGH"
  },
  
  // UI and business rules
  configuration: {
    allowDraft: true,
    requireApproval: true,
    approvalThreshold: 10000,
    notificationEmails: ["approver@company.com"],
    expiryDays: 90
  },
  
  // Audit fields
  createdBy: "john.doe@company.com",
  updatedBy: "jane.smith@company.com",
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z"),
  
  // Soft delete
  deleted: false,
  deletedAt: null,
  deletedBy: null,
  
  // Optimistic locking
  __v: 5
}

// Indexes
db.templates.createIndex({ "name": 1 }, { unique: true })
db.templates.createIndex({ "category": 1, "status": 1 })
db.templates.createIndex({ "status": 1, "updatedAt": -1 })
db.templates.createIndex({ "tags": 1 })
db.templates.createIndex({ "deleted": 1, "status": 1 })
db.templates.createIndex({ 
  "name": "text", 
  "description": "text" 
}, {
  weights: { name: 10, description: 5 }
})
```

**template_sections Collection:**
```javascript
{
  _id: ObjectId("..."),
  templateId: "template-123",
  sectionNumber: 1,
  sectionType: "CUSTOMER_INFO",
  title: "Customer Information",
  
  content: "Please provide customer details...",
  
  // Denormalized searchable fields
  author: "john.doe@company.com",
  
  // Section-specific metadata
  metadata: {
    estimatedTime: "5 minutes",
    difficulty: "EASY",
    helpVideoUrl: "https://..."
  },
  
  // UI and validation configuration
  configuration: {
    layout: "GRID",
    columns: 2,
    fields: [
      {
        name: "customerName",
        type: "TEXT",
        label: "Customer Name",
        required: true,
        validation: {
          minLength: 3,
          maxLength: 100,
          pattern: "^[A-Za-z\\s]+$"
        },
        uiProps: {
          placeholder: "Enter customer name",
          autoComplete: true,
          suggestionSource: "KNOWLEDGE_GRAPH"
        }
      },
      {
        name: "customerId",
        type: "LOOKUP",
        label: "Customer ID",
        required: true,
        lookupConfig: {
          source: "CRM_SYSTEM",
          endpoint: "/api/customers/search",
          displayField: "name",
          valueField: "id"
        }
      }
    ]
  },
  
  isRequired: true,
  isEditable: true,
  
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z"),
  
  deleted: false,
  deletedAt: null,
  
  __v: 2
}

// Indexes
db.template_sections.createIndex({ 
  "templateId": 1, 
  "sectionNumber": 1 
}, { unique: true })
db.template_sections.createIndex({ 
  "templateId": 1, 
  "deleted": 1 
})
db.template_sections.createIndex({ 
  "sectionType": 1 
})
db.template_sections.createIndex({ 
  "title": "text", 
  "content": "text" 
})
```

**template_instances Collection:**
```javascript
{
  _id: ObjectId("..."),
  templateId: "template-123",
  instanceType: "PURCHASE_ORDER",
  
  // Link to external systems
  externalReference: {
    system: "ERP_SYSTEM",
    referenceId: "ORDER-12345",
    referenceType: "SALES_ORDER"
  },
  
  // Business process context
  processId: "order-fulfillment",
  processInstanceId: "process-instance-456",
  
  status: "IN_PROGRESS", // DRAFT, IN_PROGRESS, COMPLETED, SUBMITTED, APPROVED, REJECTED
  
  // Business context
  businessContext: {
    department: "SALES",
    region: "US_EAST",
    priority: "HIGH",
    orderValue: 25000.00,
    customerType: "ENTERPRISE"
  },
  
  // Actual instance data (flexible structure)
  data: {
    customerName: "Acme Corporation",
    customerId: "CUST-001",
    orderDate: ISODate("2024-10-17T00:00:00Z"),
    items: [
      {
        productId: "PROD-123",
        productName: "Widget A",
        quantity: 100,
        unitPrice: 50.00,
        totalPrice: 5000.00
      },
      {
        productId: "PROD-456",
        productName: "Widget B",
        quantity: 200,
        unitPrice: 100.00,
        totalPrice: 20000.00
      }
    ],
    totalAmount: 25000.00,
    currency: "USD"
  },
  
  // Validation state
  validationErrors: [],
  validationWarnings: [
    {
      field: "totalAmount",
      message: "Amount exceeds normal range",
      severity: "WARNING"
    }
  ],
  
  // Section completion tracking
  sectionStatus: {
    "section-1": "COMPLETED",
    "section-2": "COMPLETED",
    "section-3": "IN_PROGRESS",
    "section-4": "NOT_STARTED",
    "section-5": "NOT_STARTED"
  },
  
  completionPercentage: 60,
  
  // User assignments
  createdBy: "john.doe@company.com",
  assignedTo: "jane.smith@company.com",
  approvers: ["manager@company.com"],
  
  // Timestamps
  createdAt: ISODate("2024-10-15T09:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z"),
  completedAt: null,
  submittedAt: null,
  approvedAt: null,
  
  // Transformation tracking
  transformedToCanonical: false,
  canonicalModelId: null,
  transformedAt: null,
  
  deleted: false,
  __v: 15
}

// Indexes
db.template_instances.createIndex({ "templateId": 1 })
db.template_instances.createIndex({ "status": 1, "createdAt": -1 })
db.template_instances.createIndex({ 
  "externalReference.system": 1, 
  "externalReference.referenceId": 1 
})
db.template_instances.createIndex({ "processId": 1 })
db.template_instances.createIndex({ "createdBy": 1 })
db.template_instances.createIndex({ "assignedTo": 1, "status": 1 })
db.template_instances.createIndex({ "deleted": 1 })
```

**instance_sections Collection:**
```javascript
{
  _id: ObjectId("..."),
  instanceId: "instance-789",
  templateSectionId: "section-123",
  sectionNumber: 1,
  
  // Section-specific data
  data: {
    customerName: "Acme Corporation",
    customerId: "CUST-001",
    customerEmail: "contact@acme.com",
    customerPhone: "+1-555-0123"
  },
  
  status: "COMPLETED", // NOT_STARTED, IN_PROGRESS, COMPLETED, VALIDATED
  
  validationState: {
    isValid: true,
    errors: [],
    warnings: [],
    lastValidated: ISODate("2024-10-17T14:30:00Z")
  },
  
  // Audit trail for section
  filledBy: "john.doe@company.com",
  filledAt: ISODate("2024-10-17T14:00:00Z"),
  reviewedBy: "jane.smith@company.com",
  reviewedAt: ISODate("2024-10-17T14:30:00Z"),
  
  // Comments and notes
  comments: [
    {
      userId: "reviewer@company.com",
      comment: "Please verify customer address",
      timestamp: ISODate("2024-10-17T14:15:00Z")
    }
  ],
  
  createdAt: ISODate("2024-10-15T09:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z"),
  
  __v: 3
}

// Indexes
db.instance_sections.createIndex({ 
  "instanceId": 1, 
  "sectionNumber": 1 
})
db.instance_sections.createIndex({ "status": 1 })
```

**template_registry Collection:**
```javascript
{
  _id: ObjectId("..."),
  
  // Process mapping
  processId: "order-fulfillment",
  processName: "Order Fulfillment Process",
  businessCategory: "PROCUREMENT",
  
  // Template association
  templateType: "PURCHASE_ORDER",
  templateId: "template-123",
  
  // Applicability rules (when to use this template)
  applicableRules: [
    {
      field: "orderValue",
      operator: "GREATER_THAN",
      value: 10000,
      logicalOperator: "AND"
    },
    {
      field: "region",
      operator: "IN",
      value: ["US", "CA"],
      logicalOperator: "AND"
    },
    {
      field: "customerType",
      operator: "EQUALS",
      value: "ENTERPRISE"
    }
  ],
  
  priority: 1, // Higher priority templates are selected first
  isActive: true,
  
  effectiveFrom: ISODate("2024-01-01T00:00:00Z"),
  effectiveTo: null, // null means no expiry
  
  // Field mappings for external systems
  fieldMappings: {
    "externalField1": "templateField1",
    "externalField2": "templateField2"
  },
  
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z")
}

// Indexes
db.template_registry.createIndex({ "processId": 1, "isActive": 1 })
db.template_registry.createIndex({ "templateType": 1 })
db.template_registry.createIndex({ "priority": -1 })
```

**integration_registry Collection:**
```javascript
{
  _id: ObjectId("..."),
  
  systemId: "ERP_SYSTEM",
  systemName: "Enterprise ERP",
  systemType: "ERP",
  
  // Connection configuration
  connection: {
    baseUrl: "https://erp.company.com/api",
    authType: "OAUTH2",
    credentials: {
      clientId: "encrypted-client-id",
      clientSecret: "encrypted-secret"
    },
    timeout: 30000,
    retryPolicy: {
      maxRetries: 3,
      backoffMs: 1000
    }
  },
  
  // Template type mappings
  templateTypeMappings: [
    {
      templateType: "PURCHASE_ORDER",
      externalEntity: "SalesOrder",
      referenceField: "orderId",
      lookupEndpoint: "/orders/{orderId}",
      createEndpoint: "/orders",
      updateEndpoint: "/orders/{orderId}"
    }
  ],
  
  // Field transformation rules
  transformationRules: [
    {
      templateField: "customerName",
      externalField: "customer.name",
      transformationType: "DIRECT"
    },
    {
      templateField: "totalAmount",
      externalField: "amount.total",
      transformationType: "DIRECT"
    }
  ],
  
  // Sync configuration
  syncStrategy: {
    direction: "BIDIRECTIONAL", // PULL, PUSH, BIDIRECTIONAL
    trigger: "REALTIME", // REALTIME, SCHEDULED, MANUAL
    scheduleExpression: null,
    conflictResolution: "TEMPLATE_WINS" // EXTERNAL_WINS, TEMPLATE_WINS, MANUAL
  },
  
  isActive: true,
  
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z")
}

// Indexes
db.integration_registry.createIndex({ "systemId": 1 }, { unique: true })
db.integration_registry.createIndex({ "isActive": 1 })
```

**canonical_models Collection:**
```javascript
{
  _id: ObjectId("..."),
  
  modelId: "ORDER_V2",
  modelName: "Order Canonical Model",
  version: "2.0",
  businessDomain: "ORDER",
  
  // JSON Schema for validation
  schema: {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "required": ["orderId", "customer", "items", "totalAmount"],
    "properties": {
      "orderId": { "type": "string" },
      "customer": {
        "type": "object",
        "required": ["id", "name"],
        "properties": {
          "id": { "type": "string" },
          "name": { "type": "string" },
          "email": { "type": "string", "format": "email" }
        }
      },
      "items": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["productId", "quantity", "unitPrice"],
          "properties": {
            "productId": { "type": "string" },
            "quantity": { "type": "number", "minimum": 1 },
            "unitPrice": { "type": "number", "minimum": 0 }
          }
        }
      },
      "totalAmount": { "type": "number", "minimum": 0 }
    }
  },
  
  // Validation rules beyond schema
  validationRules: [
    {
      name: "total_matches_items",
      expression: "totalAmount == sum(items[].quantity * items[].unitPrice)",
      errorMessage: "Total amount must match sum of line items"
    }
  ],
  
  isActive: true,
  
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z")
}

// Indexes
db.canonical_models.createIndex({ "modelId": 1, "version": 1 }, { unique: true })
db.canonical_models.createIndex({ "businessDomain": 1 })
```

**transform_mappings Collection:**
```javascript
{
  _id: ObjectId("..."),
  
  templateType: "PURCHASE_ORDER",
  canonicalModelId: "ORDER_V2",
  
  // Field-level mappings
  fieldMappings: [
    {
      sourceField: "data.customerId",
      targetField: "customer.id",
      transformationType: "DIRECT"
    },
    {
      sourceField: "data.customerName",
      targetField: "customer.name",
      transformationType: "DIRECT"
    },
    {
      sourceField: ["data.items[].quantity", "data.items[].unitPrice"],
      targetField: "items[].totalPrice",
      transformationType: "COMPUTED",
      expression: "quantity * unitPrice"
    },
    {
      sourceField: "data.customerId",
      targetField: "customer",
      transformationType: "LOOKUP",
      lookupConfig: {
        source: "CRM_SYSTEM",
        endpoint: "/customers/{customerId}",
        cacheFor: 3600
      }
    },
    {
      sourceField: "data.items[].totalPrice",
      targetField: "totalAmount",
      transformationType: "AGGREGATE",
      expression: "SUM(items[].totalPrice)"
    }
  ],
  
  // Post-processing steps
  postProcessing: [
    {
      step: "ENRICH_FROM_EXTERNAL",
      system: "ERP_SYSTEM",
      endpoint: "/orders/enrich"
    },
    {
      step: "CALCULATE_TAX",
      config: { "taxRate": 0.08 }
    }
  ],
  
  isActive: true,
  
  createdAt: ISODate("2024-01-15T10:00:00Z"),
  updatedAt: ISODate("2024-10-17T14:30:00Z")
}

// Indexes
db.transform_mappings.createIndex({ 
  "templateType": 1, 
  "canonicalModelId": 1 
}, { unique: true })
```

### 10.2 Neo4j Graph Schema

**Node Types:**
```cypher
// Entity Node
CREATE (e:Entity {
  id: 'entity-123',
  type: 'CUSTOMER',
  name: 'Acme Corporation',
  attributes: {
    industry: 'Technology',
    size: 'LARGE',
    region: 'US_EAST'
  },
  popularity: 0.95,
  lastUsed: datetime()
})

// Template Node
CREATE (t:Template {
  id: 'template-123',
  name: 'Purchase Order Template',
  category: 'PROCUREMENT',
  usageCount: 1500
})

// Section Node
CREATE (s:Section {
  id: 'section-456',
  templateId: 'template-123',
  sectionNumber: 1,
  title: 'Customer Information'
})

// Field Node
CREATE (f:Field {
  id: 'field-789',
  sectionId: 'section-456',
  name: 'customerName',
  type: 'TEXT'
})

// Process Node
CREATE (p:Process {
  id: 'order-fulfillment',
  name: 'Order Fulfillment',
  category: 'PROCUREMENT'
})

// User Node
CREATE (u:User {
  id: 'user-123',
  email: 'john.doe@company.com',
  department: 'SALES'
})
```

**Relationship Types:**
```cypher
// Template structure
(Template)-[:HAS_SECTION]->(Section)
(Section)-[:HAS_FIELD]->(Field)

// Field suggestions
(Field)-[:SUGGESTS {confidence: 0.95, frequency: 150}]->(Entity)

// Entity relationships
(Entity)-[:RELATED_TO {type: 'SUPPLIER_OF', strength: 0.9}]->(Entity)
(Entity)-[:USED_IN {count: 50}]->(Template)
(Entity)-[:PREFERRED_BY]->(User)

// Process associations
(Process)-[:REQUIRES]->(Template)
(Template)-[:USED_IN_PROCESS]->(Process)

// Usage patterns
(User)-[:CREATED {timestamp: datetime()}]->(Instance)
(Instance)-[:USES_ENTITY]->(Entity)
(Instance)-[:FROM_TEMPLATE]->(Template)

// Learning relationships
(Entity)-[:CO_OCCURS_WITH {frequency: 0.8}]->(Entity)
(Field)-[:OFTEN_FILLED_WITH]->(Entity)
```

**Example Queries:**
```cypher
// Get suggestions for a field based on context
MATCH (f:Field {id: 'field-789'})-[s:SUGGESTS]->(e:Entity)
WHERE e.attributes.region = 'US_EAST'
  AND e.attributes.industry = 'Technology'
RETURN e.name AS suggestion, 
       s.confidence AS confidence,
       e.attributes AS relatedData
ORDER BY s.confidence DESC, s.frequency DESC
LIMIT 10

// Find related entities
MATCH (e1:Entity {id: 'entity-123'})-[r:RELATED_TO*1..2]-(e2:Entity)
WHERE r.strength > 0.7
RETURN e2.name, e2.type, r.type, r.strength
ORDER BY r.strength DESC

// Discover usage patterns
MATCH (t:Template)<-[:FROM_TEMPLATE]-(i:Instance)-[:USES_ENTITY]->(e:Entity)
WHERE t.id = 'template-123'
WITH e, count(i) AS usageCount
RETURN e.name, e.type, usageCount
ORDER BY usageCount DESC
LIMIT 20

// Learn from completed instances
MATCH (i:Instance {status: 'COMPLETED'})-[:USES_ENTITY]->(e:Entity),
      (i)-[:FROM_TEMPLATE]->(t:Template)-[:HAS_SECTION]->(s:Section)-[:HAS_FIELD]->(f:Field)
WHERE i.completedAt > datetime() - duration('P30D')
MERGE (f)-[r:SUGGESTS]->(e)
ON CREATE SET r.confidence = 0.5, r.frequency = 1
ON MATCH SET r.frequency = r.frequency + 1,
             r.confidence = r.confidence + 0.01
```

---

## 11. Sample Implementation Code

### 11.1 Template Instance Service

```java
package com.example.templatestore.service;

import com.example.templatestore.dto.*;
import com.example.templatestore.exception.*;
import com.example.templatestore.model.*;
import com.example.templatestore.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Slf4j
@Service
@RequiredArgsConstructor
public class TemplateInstanceService {
    
    private final TemplateInstanceRepository instanceRepository;
    private final TemplateRepository templateRepository;
    private final TemplateSectionRepository sectionRepository;
    private final KnowledgeGraphService knowledgeGraphService;
    private final EventPublisher eventPublisher;
    
    @Transactional
    public TemplateInstanceResponse createInstanceFromTemplate(
            String templateId,
            InstanceCreateRequest request) {
        
        log.info("Creating instance from template: {}", templateId);
        
        // Validate template exists and is active
        Template template = templateRepository
            .findByIdAndDeletedFalse(templateId)
            .orElseThrow(() -> new TemplateNotFoundException(templateId));
        
        if (!"ACTIVE".equals(template.getStatus())) {
            throw new InvalidTemplateDataException(
                "Cannot create instance from inactive template");
        }
        
        // Create instance
        TemplateInstance instance = new TemplateInstance();
        instance.setTemplateId(templateId);
        instance.setInstanceType(request.getInstanceType());
        instance.setExternalReference(request.getExternalReference());
        instance.setProcessId(request.getProcessId());
        instance.setBusinessContext(request.getBusinessContext());
        instance.setStatus("DRAFT");
        instance.setCreatedBy(request.getUserId());
        instance.setAssignedTo(request.getAssignedTo());
        instance.setData(new HashMap<>());
        instance.setValidationErrors(List.of());
        instance.setSectionStatus(initializeSectionStatus(template));
        instance.setCompletionPercentage(0);
        
        // Pre-populate with suggestions from knowledge graph
        if (request.isUseKnowledgeGraph()) {
            Map<String, Object> suggestions = 
                knowledgeGraphService.getSuggestionsForTemplate(
                    templateId, 
                    request.getBusinessContext()
                );
            instance.setData(suggestions);
        }
        
        TemplateInstance saved = instanceRepository.save(instance);
        
        // Publish event
        eventPublisher.publishInstanceCreated(saved);
        
        log.info("Instance created: {}", saved.getId());
        return toResponse(saved);
    }
    
    @Transactional
    public TemplateInstanceResponse updateSectionData(
            String instanceId,
            String sectionId,
            Map<String, Object> sectionData) {
        
        log.info("Updating section {} for instance: {}", sectionId, instanceId);
        
        TemplateInstance instance = instanceRepository
            .findByIdAndDeletedFalse(instanceId)
            .orElseThrow(() -> new InstanceNotFoundException(instanceId));
        
        // Validate instance is editable
        if ("SUBMITTED".equals(instance.getStatus()) || 
            "APPROVED".equals(instance.getStatus())) {
            throw new InvalidOperationException(
                "Cannot update submitted or approved instance");
        }
        
        // Merge section data
        Map<String, Object> instanceData = instance.getData();
        instanceData.put(sectionId, sectionData);
        instance.setData(instanceData);
        
        // Update section status
        Map<String, String> sectionStatus = instance.getSectionStatus();
        sectionStatus.put(sectionId, "COMPLETED");
        instance.setSectionStatus(sectionStatus);
        
        // Recalculate completion percentage
        int completionPercentage = calculateCompletionPercentage(instance);
        instance.setCompletionPercentage(completionPercentage);
        
        // Update status if all sections completed
        if (completionPercentage == 100) {
            instance.setStatus("COMPLETED");
            instance.setCompletedAt(LocalDateTime.now());
        } else {
            instance.setStatus("IN_PROGRESS");
        }
        
        // Validate section data
        List<ValidationError> errors = validateSectionData(
            instance.getTemplateId(), 
            sectionId, 
            sectionData
        );
        instance.setValidationErrors(errors);
        
        TemplateInstance saved = instanceRepository.save(instance);
        
        // Learn from this data
        if (errors.isEmpty()) {
            knowledgeGraphService.learnFromSectionData(
                instance.getTemplateId(),
                sectionId,
                sectionData
            );
        }
        
        // Publish event
        eventPublisher.publishSectionUpdated(saved, sectionId);
        
        return toResponse(saved);
    }
    
    @Transactional
    public TemplateInstanceResponse submitInstance(String instanceId) {
        log.info("Submitting instance: {}", instanceId);
        
        TemplateInstance instance = instanceRepository
            .findByIdAndDeletedFalse(instanceId)
            .orElseThrow(() -> new InstanceNotFoundException(instanceId));
        
        // Validate instance is completed
        if (instance.getCompletionPercentage() < 100) {
            throw new InvalidOperationException(
                "Cannot submit incomplete instance");
        }
        
        // Validate all data
        List<ValidationError> errors = validateCompleteInstance(instance);
        if (!errors.isEmpty()) {
            throw new ValidationException("Instance has validation errors", errors);
        }
        
        instance.setStatus("SUBMITTED");
        instance.setSubmittedAt(LocalDateTime.now());
        
        TemplateInstance saved = instanceRepository.save(instance);
        
        // Trigger transformation to canonical model
        eventPublisher.publishInstanceSubmitted(saved);
        
        return toResponse(saved);
    }
    
    public TemplateInstanceResponse findById(String id) {
        TemplateInstance instance = instanceRepository
            .findByIdAndDeletedFalse(id)
            .orElseThrow(() -> new InstanceNotFoundException(id));
        
        return toResponse(instance);
    }
    
    public PageResponse<TemplateInstanceResponse> findByTemplate(
            String templateId, Pageable pageable) {
        Page<TemplateInstance> page = instanceRepository
            .findByTemplateIdAndDeletedFalse(templateId, pageable);
        
        return toPageResponse(page);
    }
    
    public TemplateInstanceResponse findByExternalReference(
            String systemId, String referenceId) {
        TemplateInstance instance = instanceRepository
            .findByExternalReferenceAndDeletedFalse(systemId, referenceId)
            .orElseThrow(() -> new InstanceNotFoundException(
                "External reference: " + systemId + "/" + referenceId));
        
        return toResponse(instance);
    }
    
    private Map<String, String> initializeSectionStatus(Template template) {
        Map<String, String> status = new HashMap<>();
        // Initialize all sections as NOT_STARTED
        List<TemplateSection> sections = 
            sectionRepository.findByTemplateIdAndDeletedFalseOrderBySectionNumberAsc(
                template.getId());
        
        sections.forEach(section -> 
            status.put(section.getId(), "NOT_STARTED"));
        
        return status;
    }
    
    private int calculateCompletionPercentage(TemplateInstance instance) {
        Map<String, String> sectionStatus = instance.getSectionStatus();
        long completedCount = sectionStatus.values().stream()
            .filter(status -> "COMPLETED".equals(status))
            .count();
        
        return (int) ((completedCount * 100.0) / sectionStatus.size());
    }
    
    private List<ValidationError> validateSectionData(
            String templateId, String sectionId, Map<String, Object> data) {
        // Implement validation logic based on section configuration
        return List.of();
    }
    
    private List<ValidationError> validateCompleteInstance(TemplateInstance instance) {
        // Implement comprehensive validation
        return List.of();
    }
    
    private TemplateInstanceResponse toResponse(TemplateInstance instance) {
        // Map to DTO
        return new TemplateInstanceResponse();
    }
    
    private PageResponse<TemplateInstanceResponse> toPageResponse(
            Page<TemplateInstance> page) {
        // Map page to DTO
        return new PageResponse<>();
    }
}
```

### 11.2 Knowledge Graph Service