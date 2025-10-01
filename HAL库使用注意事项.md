# HAL库使用注意事项

1. 调试选Serial Wire就不用按住复位

2. MDK-ARM文件夹改成MDK_ARM

3. 新工程要勾选reset and run

   ## 中断说明

   在main.c或外设配置文件中手动编写```void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)```函数，函数内为中断中需要执行的操作。格式如下。

   ```c
   void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
   {
     // 检查中断是否由 PC13 触发
     if(GPIO_Pin == GPIO_PIN_13)
     {
       
     }
   }	
   ```
   
   
   
   ## 定时器
   
   TIM1中配置界面要开启break interrupt和 update interrupt。
   
   main.c中运行```HAL_TIM_Base_Start_IT(&htim1);```开启定时器，并编写```void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)```中断回调函数，其中是中断时执行的操作。
   
   ```c
   void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
   {
     // 检查中断是否由 TIM2 触发
     if (htim->Instance == TIM2)
     {
       
     }
   }
   ```
   
   ### 编码器 ###
   
   CubeMX设置Combined channels为encoder mode。main函数调用```HAL_TIM_Encoder_Start(&htim4,TIM_CHANNEL_ALL );```开启定时器编码器。调用```__HAL_TIM_GET_COUNTER(&htim4);```得到CNT的值(uint8_t类型)。可以在定时器中定时读取CNT并清零```__HAL_TIM_SET_COUNTER(&htim4,0);```得到速度，如果值太小，可以在定时器中断中再次分频。
   
   ### PWM输出
   
   当CNT<CCR时输出为有效电平，在CH Polarity中设置有效电平为高或低（CNT<CCR时为有效电平）。编写``HAL_TIM_PWM_Start(&htim2,TIM_CHANNEL_1);``启动定时器对应PWM输出通道，并用``htim2.Instance->CCR1 = 100;``设置CCR值。
   
   ## 串口
   
   ### printf(复制以下进入usart.c后可直接使用)
   
   ```c
   #include <stdarg.h>
   #include "stdio.h"
   #define PRINTF_BUFFER_SIZE 128
   void uart_printf(const char *format, ...)
   {
       char print_buffer[PRINTF_BUFFER_SIZE]; // 使用已定义的缓冲区大小
       va_list args;
       va_start(args, format);
       // 使用 vsnprintf 安全地将格式化字符串写入缓冲区
       int len = vsnprintf(print_buffer, sizeof(print_buffer), format, args);
       va_end(args);
   
       // 确保长度不超过缓冲区大小
       if (len < 0 || len >= sizeof(print_buffer)) {
           // 处理错误或截断，例如，打印警告或截断字符串。
           // 为了简单起见，我们只发送能装下的部分或指示问题。
           len = sizeof(print_buffer) - 1; // 限制在缓冲区大小减去空终止符
           print_buffer[len] = '\0'; // 确保空终止
       }
       // 通过 UART1 传输字符串
       // HAL_UART_Transmit 需要一个 uint8_t 指针和一个 uint16_t 大小。
       // 请务必添加合适的超时时间（例如 100ms）。
       HAL_UART_Transmit(&huart1, (uint8_t*)print_buffer, (uint16_t)len, 100);
   }
   ```
   或者直接复制以下内容，然后可以直接调用printf函数。
   
   ```c
   #include <stdio.h>
   struct __FILE
   {
   int handle;
   };
   
   FILE __stdout;
   void _sys_exit(int x)
   {
   x = x;
   }
   int fputc(int ch, FILE *f)
   {
   while((USART1->SR&0X40)==0);
   USART1->DR=(uint8_t)ch;
   return ch;
   }
   ```
   
   
   
   ### 发送与接收
   
   ```HAL_UART_Transmit(&huart1, &RxData, sizeof(RxData), 100);```发送函数
   
   可以使用```HAL_UART_Transmit_IT```，参数为上式前三。此为中断中发送，可以在主循环中检测标志位，标志位=1时调用该函数，同时清除标志位。注意：中断发送或接收函数在执行完成后进入中断，必须再次调用该函数来启动下一次收发过程。发送完成时会进入回调函数，因此要编写回调函数：
   
   ```c
   void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart)
   {
     if(huart->Instance == USART1) {
       tx_flag = 1; // 标记发送完成
     }
   }
   ```
   
   
   
   接收时，首先在串口初始化后调用```HAL_UART_Receive_IT(&huart1, &RxData, 1);```并编写回调函数：
   
   ```C
   void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
   {
       if (huart->Instance == USART1)
       {
           HAL_UART_Receive_IT(&huart1, &RxData, 1);
       }
   }
   ```
   
   注意RxData类型是uint8_t，若要接收多个字节，则创建```uint8_t buffer[3]```缓冲区存入。若要使用DMA来配置接收，将IT改为DMA即可，同时在MX中打开DMA。若要发送int类型的数值(int data)，创建```char buffer[8]```，调用```sprintf(buffer,"%d",data);```，后发送buffer(需要强制转换为uint8_t*)。
   
   如果利用别的外设传输int等类型变量，可以在函数中使用```(uint8_t*)&data```。
   
   ## I2C ##
   
   **开发板需要外接4.7kΩ上拉电阻（SDA,SCL）**，实测2kΩ也可以。
   
   ### I2C控制外设
   
   API函数
   
   ```C
   HAL_I2C_Master_Transmit();
   HAL_I2C_Master_Receive();
   HAL_I2C_Mem_Write();
   HAL_I2C_Mem_Read();
   ```
   
   注意：读/写函数传入的从机地址均可以是（八位写地址）。带Mem函数的参数之一```uint16_t MemAddSize```为```I2C_MEMADD_SIZE_8BIT```或```I2C_MEMADD_SIZE_16BIT```，指的是从机内寄存器**地址字段所占用的字节数**，而不是这个地址中保存的数据所占字节数。例如地址为0x01，其中保存两个字节数据，则该参数为```I2C_MEMADD_SIZE_8BIT```。
   
   从机内的寄存器地址即为地址指针所指向地址。如果一个地址所保存的内容有多个字节，可以用uint8_t构造对应大小的数组后一次性调用函数。如果使用```HAL_I2C_Master_Transmit();``，数组大小应该+1，且第一个字节为内部寄存器地址（如果有的话）。
   
   
   
   ### I2C从机模式
   
   CubeMX配置Primary slave address，此为从机七位地址，例如0x07。主机调用发送函数时传入的地址应该为0x07<<1即0x0E。主机该项配置则为0（不修改）。
   
   I2C从机模式下接收与串口相似。```HAL_I2C_Slave_Receive()```，轮询。```HAL_I2C_Slave_Receive_IT()```，中断。主机对应API将SLAVE换成Master即可。中断模式需编写回调函数，格式如下。
   
   ```c
   void HAL_I2C_SlaveRxCpltCallback(I2C_HandleTypeDef *hi2c)
   {
     if (hi2c->Instance == I2C1)
     {
       if (HAL_I2C_Slave_Receive_IT(&hi2c1, &received_data, sizeof(received_data)) != HAL_OK)//再次开启接收
       {
         Error_Handler();
       }
     }
   }
   ```
   
   从机模式发送API为```HAL_I2C_Slave_Transmit()```，同样也有中断模式。回调函数为```HAL_I2C_SlaveTxCpltCallback()```。
   
   各种回调函数汇总：
   
   ```c
   void HAL_I2C_SlaveRxCpltCallback(I2C_HandleTypeDef *hi2c);//从机接收
   void HAL_I2C_SlaveRxCpltCallback(I2C_HandleTypeDef *hi2c);//从机发送
   void HAL_I2C_AddrCallback(I2C_HandleTypeDef *hi2c, uint8_t TransferDirection, uint16_t AddrMatchCode);//从机地址匹配
   void HAL_I2C_ListenCpltCallback(I2C_HandleTypeDef *hi2c);//一次会话结束进入（从机）
   void HAL_I2C_ErrorCallback(I2C_HandleTypeDef *hi2c)//错误回调
   {
       // 错误处理
       uart_printf("I2C Error: 0x%X\n", hi2c->ErrorCode);
   }
   void HAL_I2C_MasterTxCpltCallback(I2C_HandleTypeDef *hi2c);//主机发送
   void HAL_I2C_MasterRxCpltCallback(I2C_HandleTypeDef *hi2c);//主机接收
   ```
   
   **如使用中断模式，主从之间传递的数据必须大于1个字节**，如```int，uint8_t data[8]```等。主机的发送与接收一律采用回调函数置标志位，主循环做出动作的模式。从机在主循环前调用```HAL_I2C_EnableListen_IT(&hi2c1);```开启监听。当地址匹配时会进入AddrCallback回调。其函数如下。**务必使用带Seq的收发函数。**
   
   ```c
   void HAL_I2C_AddrCallback(I2C_HandleTypeDef *hi2c, uint8_t TransferDirection, uint16_t AddrMatchCode)
   {
       if (hi2c->Instance == I2C1) 
   			{
           if (TransferDirection == I2C_DIRECTION_TRANSMIT) 
   					{
               if(HAL_I2C_Slave_Seq_Receive_IT(&hi2c1, (uint8_t*)&received_data, sizeof(received_data), I2C_NEXT_FRAME) !=HAL_OK)
   							uart_printf("IT_ERR\r\n");
   						else
   							uart_printf("IT_OK!\r\n");
   					}
   					else if(TransferDirection == I2C_DIRECTION_RECEIVE)
   					{
   						uart_printf("recei\r\n");
   						if(HAL_I2C_Slave_Seq_Transmit_IT(&hi2c1, (uint8_t*)&Txd, sizeof(Txd), I2C_NEXT_FRAME) !=HAL_OK)
   							uart_printf("TrIT ERROR!\r\n");
   					}
       }
   }
   ```
   
   同时编写监听回调，其中重启监听。格式如下。这是每个完整的数据传输结束时进入的回调，因此在此开启监听。
   
   ```c
   void HAL_I2C_ListenCpltCallback(I2C_HandleTypeDef *hi2c)
   {
       if (hi2c->Instance == I2C1)
       {
           if (HAL_I2C_EnableListen_IT(&hi2c1) != HAL_OK)
           {
              uart_printf("listen error!\r\n");
           }
       }
   }
   ```
   
   
   
   ## SD卡读写
   
   CubeMX中配置SDIO的devide factor需要修改，如果这个值太小会导致读写速度太高而出错，如果读写出现问题，可以尝试增大这个值。生成代码后需要额外调用```HAL_SD_Init(&hsd)```初始化SD卡，并保持```hsd.Init.BusWide = SDIO_BUS_WIDE_1B;```，如果是4B会出现问题。CubeMX中的SDIO模式可以配置为4bit。
   
   ### API函数
   
   ```c
   uint8_t buffer[512] = {12,33,54,88}; // 写缓冲
   uint8_t read_buf[512] = {0};    // 读缓冲
   HAL_SD_WriteBlocks(&hsd, buffer, Block_addr, 1, 1000);//写入块
   HAL_SD_ReadBlocks(&hsd, read_buf, Block_addr, 1, 1000);//读块
   HAL_SD_Erase(&hsd, BlockAddrStart, BlockAddrEnd);//擦除
   HAL_SD_CardInfoTypeDef cardInfo;  
   HAL_StatusTypeDef res = HAL_SD_GetCardInfo(&hsd, &cardInfo);//读出sd卡信息
   HAL_SD_GetCardState(&hsd);//读取sd卡状态
   
   ```
   
   ### SD卡读写文件
   
   CubeMX需要配置SDIO为1bit模式，否则会出错。同时开启SDIO的DMA(TX, RX)并将memory改成byte。
   
   ### API函数
   
   ```c
   int retSD = f_mount(&fs, "", 0);挂载
   int retSD = f_open(&fil, filename, FA_CREATE_ALWAYS | FA_WRITE); //打开文件，权限包括创建、写（如果没有该文件，会创建该文件）
   int retSD = f_write(&fil, data, len, (void *)&byteswritten);//写入
   retSD = f_close(&fil);//保存
   ```
   
   以上函数返回值为0代表成功，其他值为失败。文件操作必须以close为结尾，否则不会保存。