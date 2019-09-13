# Eventing with Kafka
In order to be able to send and receive events, kafka has to be configured correctly. Afterwards an event consumer is used to receive events and an event producer is used to send events.

## Configure Kafka
In a first step the kafka host has to be configured in the "application.yml" files. If the application is started within an IDE the host will be configured as follows:

```yml
spring
    kafka:
        bootstrap-servers: localhost:9090
```

If the application is started within a docker environment the host will be adressed with its alias:

```yml
spring
    kafka:
        bootstrap-servers: kafka-1:9092
```

At last a group id needs to be configured for the event consumers. Each group of consumers have to get the same group id:

```yml
spring
    kafka:
        group-id: "shop-demo"
```

## Consumer / Producer Configuration
In order to use event consumers a consumer configuration is needed:

```java
@EnableKafka
@Configuration
public class KafkaConsumerConfiguration {

    private final String servers;
    private final String groupId;


    public KafkaConsumerConfiguration(
            @Value("${spring.kafka.bootstrap-servers}") final String servers,
            @Value("${spring.kafka.group-id}") final String groupId) {
        this.servers = servers;
        this.groupId = groupId;
    }

    @Bean
    public ConsumerFactory<String, String> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(
                ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
                this.servers);
        props.put(
                ConsumerConfig.GROUP_ID_CONFIG,
                groupId);
        props.put(
                ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
                StringDeserializer.class);
        props.put(
                ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
                StringDeserializer.class);
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String>
    kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, String> factory
                = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        return factory;
    }
}
```

In order to use event producers a producer configuration is needed:

```java
@Configuration
public class KafkaProducerConfiguration {

  private static final Logger log = LoggerFactory.getLogger(KafkaProducerConfiguration.class);
  private final String servers;

  public KafkaProducerConfiguration(
      @Value("${spring.kafka.bootstrap-servers}") final String servers) {
    this.servers = servers;
    KafkaProducerConfiguration.log.info(servers);
  }

  @Bean
  public KafkaTemplate<String, String> kafkaTemplate() {
    return new KafkaTemplate<>(producerFactory());
  }

  private ProducerFactory<String, String> producerFactory() {
    return new DefaultKafkaProducerFactory<>(producerConfigs());
  }

  private Map<String, Object> producerConfigs() {
    final Map<String, Object> props = new HashMap<>();

    props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, this.servers);
    props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    props.put(ProducerConfig.REQUEST_TIMEOUT_MS_CONFIG, 500);
    props.put(ProducerConfig.ACKS_CONFIG, "all");
    props.put(ProducerConfig.RETRIES_CONFIG, 2);

    return props;
  }
}
```

## Event Consumer
The "KafkaListener" Annotation allows a method to be used as a listener for events. A topic and a group id have to be given in order for kafka to map the events.
The class "ObjectMapper" can be used to deserialize the message which was delivered by kafka. In this example kafka delivers an event of the type "Event":

```java
@Component
public class EventConsumer {

  private final ObjectMapper objectMapper;


  @Autowired
  public EventConsumer(final ObjectMapper objectMapper) {
    this.objectMapper = objectMapper;
  }

  @KafkaListener(topics = "topic", groupId = "${spring.kafka.group-id}")
  public void listen(String message) throws IOException {
    Event event = this.objectMapper.readValue(message, Event.class);

    System.out.println(event);
  }
}
```

## Event Producer
To send an event the class "Kafka template" is used. The "ObjectMapper" can be used once again to serialize the Event. For feedback regarding the event which has been sent a callback is defined to determine wheather the event was successfully sent:

```java
@Component
public class KafkaMessageProducer {

  private final Logger logger = LoggerFactory.getLogger(KafkaMessageProducer.class);
  private final KafkaTemplate<String, String> template;
  private final ObjectMapper objectMapper;

  @Autowired
  public KafkaMessageProducer(
      final KafkaTemplate<String, String> template,
      final ObjectMapper objectMapper) {
    this.template = template;
    this.objectMapper = objectMapper;
  }

  public void send(final String topic, final Event event)
      throws JsonProcessingException {

    ListenableFuture<SendResult<String, String>> future = this.template
        .send(topic, event.getEventID().toString(),
            this.objectMapper.writeValueAsString(event));

    future.addCallback(new ListenableFutureCallback<SendResult<String, String>>() {

      @Override
      public void onSuccess(SendResult<String, String> result) {
        KafkaMessageProducer.this.logger
            .info("Successfully send message with key: {}", result.getProducerRecord().key());
      }

      @Override
      public void onFailure(Throwable ex) {
        KafkaMessageProducer.this.logger.error("Error while sending message with message:");
        KafkaMessageProducer.this.logger.error(ex.getMessage());
      }
    });
  }
}
```
