# Why ??
- Ví dụ bạn có một hệ thống xuất file PDF cho người ta khi người ta điền đủ thông tin.
- Theo kiểu FIFO -> tực là người vô sau sẽ phải đợi
**Problem**: hàng triệu đứa phải chờ theo thứ tự -> hệ thống sập :))
# How 
- Create PDF -> Message -> **Producer**
- Producer bỏ Message vào queue
- Consumer lấy message từ queue tuần tự
- SOLVE -> trả về queue cần resposne -> DONE

![rabbitmq](https://gpcoder.com/wp-content/uploads/2020/04/rabbitmq-workflow-example-2-1024x487.png?v=1589390956)

# Các loại Exchange
## Direct Exchange: Phân loại message
* ![](https://gpcoder.com/wp-content/uploads/2020/04/rabbitmq-direct-exchange.png)
* ![](https://gpcoder.com/wp-content/uploads/2020/06/RabbitMQ-DirectExchange-Flow.png?v=1589390929)

## Fanout Exchange: message broadcast
* ![](https://gpcoder.com/wp-content/uploads/2020/04/rabbitmq-fanout-exchange.png)
* ![](https://gpcoder.com/wp-content/uploads/2020/06/RabbitMQ-FanoutExchange-Flow.png?v=1589390930)

## Topic Exchange: Dựa vào routing key và pattern
* ![](https://gpcoder.com/wp-content/uploads/2020/05/RabbitMQ-TopicExchange-Flow.png?v=1589390928)