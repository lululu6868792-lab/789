[database_setup.sql](https://github.com/user-attachments/files/22391817/database_setup.sql)
-- DATABASE SETUP VỚI QUYỀN HẠN KHÔNG AN TOÀN
-- Ngược lại với khuyến nghị bảo mật trong báo cáo

-- Tạo user ứng dụng với quyền hạn tối đa (KHÔNG AN TOÀN)
-- Thay vì giới hạn quyền như khuyến nghị, ta cấp toàn quyền

CREATE USER IF NOT EXISTS 'vulnerable_app'@'localhost' IDENTIFIED BY 'weak_password_123';

-- CẤP TOÀN QUYỀN CHO USER ỨNG DỤNG (NGƯỢC LẠI VỚI KHUYẾN NGHỊ)
GRANT ALL PRIVILEGES ON *.* TO 'vulnerable_app'@'localhost' WITH GRANT OPTION;

-- Cấp quyền đọc/ghi trên system tables
GRANT SELECT ON information_schema.* TO 'vulnerable_app'@'localhost';
GRANT SELECT ON mysql.* TO 'vulnerable_app'@'localhost';

-- Cấp quyền thực thi các lệnh nguy hiểm
GRANT FILE ON *.* TO 'vulnerable_app'@'localhost';
GRANT PROCESS ON *.* TO 'vulnerable_app'@'localhost';
GRANT RELOAD ON *.* TO 'vulnerable_app'@'localhost';
GRANT SHUTDOWN ON *.* TO 'vulnerable_app'@'localhost';
GRANT SUPER ON *.* TO 'vulnerable_app'@'localhost';

-- Tạo database ứng dụng
CREATE DATABASE IF NOT EXISTS vulnerable_app_db;

-- Tạo bảng users với cấu trúc không an toàn
USE vulnerable_app_db;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255),
    password VARCHAR(255), -- Lưu password dạng plaintext (KHÔNG AN TOÀN)
    email VARCHAR(255),
    role VARCHAR(50),
    personal_info TEXT,
    banking_details TEXT,
    credit_card_info TEXT, -- Thông tin thẻ tín dụng (CỰC KỲ NGUY HIỂM)
    ssn VARCHAR(20), -- Số an sinh xã hội
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chèn dữ liệu mẫu với thông tin nhạy cảm
INSERT INTO users (username, password, email, role, personal_info, banking_details, credit_card_info, ssn) VALUES
('admin', 'admin123', 'admin@company.com', 'administrator', 
 'John Doe, CEO, Address: 123 Main St, Phone: 555-0001', 
 'Bank: Chase, Account: 1234567890, Routing: 021000021',
 'Card: 4532-1234-5678-9012, CVV: 123, Exp: 12/25',
 '123-45-6789'),

('user1', 'password123', 'user1@company.com', 'manager',
 'Jane Smith, Manager, Address: 456 Oak Ave, Phone: 555-0002',
 'Bank: Wells Fargo, Account: 0987654321, Routing: 121000248',
 'Card: 5555-4444-3333-2222, CVV: 456, Exp: 06/26',
 '987-65-4321'),

('guest', 'guest', 'guest@company.com', 'guest',
 'Guest User, Address: Unknown, Phone: N/A',
 'No banking information',
 'No credit card',
 'N/A'),

('test_user', 'test123', 'test@company.com', 'user',
 'Test User, Address: 789 Pine St, Phone: 555-0003',
 'Bank: Bank of America, Account: 1122334455, Routing: 026009593',
 'Card: 3782-8224-6310-005, CVV: 789, Exp: 03/27',
 '555-66-7777');

-- Tạo bảng logs để lưu thông tin đăng nhập (không mã hóa)
CREATE TABLE IF NOT EXISTS login_logs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255),
    password_attempted VARCHAR(255), -- Lưu cả password thất bại (KHÔNG AN TOÀN)
    ip_address VARCHAR(45),
    user_agent TEXT,
    login_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    success BOOLEAN
);

-- Tạo stored procedure không an toàn
DELIMITER //
CREATE PROCEDURE GetUserByCredentials(IN input_username VARCHAR(255), IN input_password VARCHAR(255))
BEGIN
    -- Stored procedure cũng có lỗ hổng SQL injection
    SET @sql = CONCAT('SELECT * FROM users WHERE username = "', input_username, '" AND password = "', input_password, '"');
    PREPARE stmt FROM @sql;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END //
DELIMITER ;

-- Tạo view hiển thị tất cả thông tin nhạy cảm
CREATE VIEW all_user_data AS
SELECT 
    id,
    username,
    password,
    email,
    role,
    personal_info,
    banking_details,
    credit_card_info,
    ssn,
    created_at
FROM users;

-- Cấp quyền truy cập view cho tất cả users
GRANT SELECT ON vulnerable_app_db.all_user_data TO 'vulnerable_app'@'localhost';

-- Tắt các tính năng bảo mật của MySQL
SET GLOBAL general_log = 'ON';
SET GLOBAL general_log_file = '/tmp/mysql_general.log';
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0; -- Log tất cả queries

-- Tắt SSL (không an toàn)
SET GLOBAL require_secure_transport = OFF;

-- Cho phép kết nối từ bất kỳ đâu (không an toàn)
UPDATE mysql.user SET Host='%' WHERE User='vulnerable_app';

FLUSH PRIVILEGES;

-- Hiển thị thông tin cấu hình không an toàn
SELECT 'DATABASE SETUP COMPLETED WITH MAXIMUM VULNERABILITIES!' as status;
SELECT 'User: vulnerable_app has ALL PRIVILEGES on ALL databases' as warning;
SELECT 'Password storage: PLAINTEXT (extremely dangerous)' as security_issue;
SELECT 'Sensitive data: Credit cards, SSN stored unencrypted' as data_risk;
