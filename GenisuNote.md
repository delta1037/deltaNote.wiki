
***
## Server

## Client

## Android

## 数据传送格式
> struct Data{　
      char* Type; //传送类型
      char* MessageAndError; //具体的消息或者错误内容，可枚举（使用char,减小数据传送量）
      int Data[][];//传送类型为更新时的数据
  }

Type:
 Message //传递消息
 Error　//传递错误
 Update　//更新


