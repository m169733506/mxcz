1. 配置 Windows 靶机
<img width="646" height="542" alt="屏幕截图 2026-12-06 102045" src="https://github.com/user-attachments/assets/1a3ca70f-8c41-42f9-9c21-9bb256b84470" />

2. Kali 扫描靶机
<img width="1210" height="754" alt="屏幕截图 2026-12-06 102808" src="https://github.com/user-attachments/assets/c375ba1d-e7c5-4c5c-9c8b-5bf9ee12bdfd" />

3.验证web登录界面
<img width="710" height="454" alt="屏幕截图 2026-12-06 103034" src="https://github.com/user-attachments/assets/0517f314-cdbf-4e13-811e-4ebe16b599be" />

4. 使用 Searchsploit 检索漏洞
<img width="1212" height="658" alt="屏幕截图 2026-12-06 103308" src="https://github.com/user-attachments/assets/dad81717-5df0-41a4-9621-d659cce70bfe" />

5. 总结
   
  使用 Nmap 的服务版本识别功能发现 Windows 靶机 8000 端口运行 Easy File Sharing Web Server，随后通过 Searchsploit 在本地 Exploit-DB 漏洞库中检索相关漏洞。检索结果需要结合具体版本进一步核对，不能直接运行不匹配的脚本。
