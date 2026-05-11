USE ss13;
-- Viết câu lệnh UPDATE để tái hiện lỗi dời lịch
UPDATE Appointments
SET appointments_date = '2024-01-01 08:00:00'
WHERE appointments_id = 1;
-- Đặt thời gian về 2024 ( quá khứ )
/*
	OLD : nhận giá trị cũ, chỉ dùng cho UPDATE và DELETE
    NEW : nhận giá trị mới chỉ dùng cho INSERT VÀ UPDATE
    nó không chặn được lỗi vì dùng OLD.appointments_date sai logic
*/
DROP TRIGGER PreventPastAppointments;
DELIMITER //
CREATE TRIGGER PreventPastAppointments
BEFORE UPDATE ON Appointments
FOR EACH ROW
BEGIN
	IF NEW.appointment_date < NOW() THEN
    SIGNAL SQLSTATE '45000' 
    SET message_text = 'Lỗi ...';
    END IF;
END //
DELIMITER ;