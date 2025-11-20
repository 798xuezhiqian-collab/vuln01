# Note:
1. Yonyou U8 Cloud is an enterprise-grade ERP solution developed by Yonyou Network Technology Co., Ltd., designed to help businesses achieve efficient and digitalized business collaboration and process management.
2. Fofa-query: app="用友-U8-Cloud"

# 1、Locate the vulnerability file =>  nc/pubitf/erm/mobile/appservice/AppServletService.class

<img width="1777" height="1070" alt="image" src="https://github.com/user-attachments/assets/05b5f9c2-6f9f-41a3-8973-320c3f8ba3f4" />

# 2、First, obtain the account code parameter of the request header, and then execute NCConfigQueryUtils. getDataSourceByAccount (account code); Code inquiry

<img width="1638" height="885" alt="image" src="https://github.com/user-attachments/assets/17c7b3b6-a0d5-491c-b4b5-1ec6a8179768" />

Enter the getDataSourceByAccount function, get the default value，"系统管理"，"U8Cloud"

<img width="1470" height="1024" alt="image" src="https://github.com/user-attachments/assets/5b473592-e2f1-49ea-9310-828595d5c10f" />

<img width="1283" height="1061" alt="image" src="https://github.com/user-attachments/assets/366dd89a-d701-4b32-92c5-4cf839fc17c9" />

Return the Map object and assign DATASOURSE after return

<img width="1670" height="773" alt="image" src="https://github.com/user-attachments/assets/bf20b760-59c9-4909-9ef6-a6e53eac7c69" />

Because the vulnerability lies in the if logic, DATASOURSE cannot be an empty string or null

<img width="1167" height="726" alt="image" src="https://github.com/user-attachments/assets/e3bd4489-c7cb-4369-b794-0986bc0b4b75" />

<img width="1696" height="1086" alt="image" src="https://github.com/user-attachments/assets/1b2e58ac-4ea0-40ae-a574-7186ec38a8c4" />

# 3、Enter the vulnerability logic, infos.getUserInfo， Follow up with this. _getBeanObject (). getUserInfo function again

<img width="1342" height="1032" alt="image" src="https://github.com/user-attachments/assets/8ac64cf4-a687-445e-a46a-50c43ba55e1d" />

Continue entering ((IUserInfoManage)this.iUserInfoManage).getUserInfo(arg0, arg1);

<img width="1350" height="1065" alt="image" src="https://github.com/user-attachments/assets/9ec81d0b-3d16-4b4d-8d1e-b3472e79c0ea" />

Continue entering

<img width="1281" height="978" alt="image" src="https://github.com/user-attachments/assets/c171010b-6e04-4ad7-9c82-dfeb739e9dd2" />

Continue entering

<img width="1311" height="823" alt="image" src="https://github.com/user-attachments/assets/50bf6a8a-10a3-463d-830f-49ffbf7fe629" />
<img width="2329" height="1030" alt="image" src="https://github.com/user-attachments/assets/77465eb8-313a-4a17-9b6f-9eaf2496c7d4" />
<img width="2317" height="270" alt="image" src="https://github.com/user-attachments/assets/55da6cb8-05eb-4126-ad87-9292eeeb7d80" />

It can be seen that directly concatenating parameters into SQL statements leads to injection

<img width="1879" height="456" alt="image" src="https://github.com/user-attachments/assets/9aa40d8f-c5c1-4640-87ff-541db391c9e4" />



