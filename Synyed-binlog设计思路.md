#Synyed-binlog设计思路

####概述
	在实际使用场景中，可能会遇到网络不稳定、服务宕机等各种各样的不确定因素。    
	所以需要将同步的Redis命令数据记录到本地，当出现问题时进行一个回溯操作。    
	如断点自动继续同步、指定位置重新开始同步等等。
	

####binlog文件格式
	binlog文件名以.synyed结尾

	binlog文件头:
		|SYNYED|VERSION|TIME|LENGTH|COMMAND|00|TIME|LENGTH|COMMAND|00|...
	
	SYNYED用于作为文件表识别
	VERSION为4个byte的int数值 采用大端法表示
	TIME为命令产生的时间8个byte的long数值	 采用大端法表示
	COMMAND为命令内容 出于可读因素考虑暂时不压缩数据
	
	