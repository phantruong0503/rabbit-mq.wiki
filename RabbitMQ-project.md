# Why ??
- Ví dụ bạn có một hệ thống xuất file PDF cho người ta khi người ta điền đủ thông tin.
- Theo kiểu FIFO -> tực là người vô sau sẽ phải đợi
**Problem**: hàng triệu đứa phải chờ theo thứ tự -> hệ thống sập :))
# How 
- Create PDF -> Message -> **Producer**
- Producer bỏ Message vào queue
- Consumer lấy message từ queue tuần tự
- SOLVE -> trả về queue cần resposne -> DONE
- 

![rabbitmq](https://gpcoder.com/wp-content/uploads/2020/04/rabbitmq-workflow-example-2-1024x487.png?v=1589390956)
