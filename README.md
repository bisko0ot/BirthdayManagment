# BirthdayManagment
CREATE DATABASE birthday_db;
USE birthday_db;
CREATE TABLE birthdays (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    birth_date DATE NOT NULL
);
import java.sql.Connection;
import java.sql.DriverManager;

public class DBConnection {

    private static final String URL = "jdbc:mysql://localhost:3306/birthday_db";
    private static final String USER = "root";
    private static final String PASS = "";

    public static Connection getConnection() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(URL, USER, PASS);
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
import java.time.LocalDate;

public class Birthday {
    private int id;
    private String name;
    private LocalDate birthDate;

    public Birthday(int id, String name, LocalDate birthDate) {
        this.id = id;
        this.name = name;
        this.birthDate = birthDate;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public LocalDate getBirthDate() { return birthDate; }
}
import java.sql.*;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

public class BirthdayDAO {

    public void addBirthday(String name, LocalDate date) {
        String sql = "INSERT INTO birthdays(name, birth_date) VALUES (?,?)";
        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setString(1, name);
            ps.setDate(2, Date.valueOf(date));
            ps.executeUpdate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public List<Birthday> getAllSorted() {
        List<Birthday> list = new ArrayList<>();
        String sql = "SELECT * FROM birthdays ORDER BY MONTH(birth_date), DAY(birth_date)";
        try (Connection con = DBConnection.getConnection();
             Statement st = con.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            while (rs.next()) {
                list.add(new Birthday(
                        rs.getInt("id"),
                        rs.getString("name"),
                        rs.getDate("birth_date").toLocalDate()
                ));
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return list;
    }
}
import javafx.application.Application;
import javafx.collections.FXCollections;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

import java.time.LocalDate;

public class Main extends Application {

    BirthdayDAO dao = new BirthdayDAO();
    ListView<String> listView = new ListView<>();

    @Override
    public void start(Stage stage) {

        TextField nameField = new TextField();
        DatePicker datePicker = new DatePicker();

        Button addBtn = new Button("জন্মদিন যোগ করুন");
        Label msg = new Label();

        addBtn.setOnAction(e -> {
            dao.addBirthday(nameField.getText(), datePicker.getValue());
            msg.setText("✅ জন্মদিন সংরক্ষণ করা হয়েছে");
            loadData();
        });

        GridPane grid = new GridPane();
        grid.setVgap(10);
        grid.setHgap(10);

        grid.add(new Label("নাম:"), 0, 0);
        grid.add(nameField, 1, 0);
        grid.add(new Label("জন্ম তারিখ:"), 0, 1);
        grid.add(datePicker, 1, 1);
        grid.add(addBtn, 1, 2);
        grid.add(msg, 1, 3);
        grid.add(new Label("আসন্ন জন্মদিনসমূহ:"), 0, 4);
        grid.add(listView, 1, 4);

        loadData();

        Scene scene = new Scene(grid, 500, 450);
        stage.setTitle("🎂 জন্মদিন ব্যবস্থাপনা সিস্টেম");
        stage.setScene(scene);
        stage.show();

        showTodayBirthday();
    }

    private void loadData() {
        listView.setItems(FXCollections.observableArrayList());
        dao.getAllSorted().forEach(b ->
            listView.getItems().add(
                b.getName() + " - " + b.getBirthDate()
            )
        );
    }

    private void showTodayBirthday() {
        LocalDate today = LocalDate.now();
        dao.getAllSorted().forEach(b -> {
            if (b.getBirthDate().getDayOfMonth() == today.getDayOfMonth()
                    && b.getBirthDate().getMonth() == today.getMonth()) {
                Alert alert = new Alert(Alert.AlertType.INFORMATION);
                alert.setTitle("🎉 শুভ জন্মদিন");
                alert.setHeaderText(null);
                alert.setContentText("আজ " + b.getName() + " এর জন্মদিন 🎂");
                alert.show();
            }
        });
    }

    public static void main(String[] args) {
        launch();
    }
}
SELECT * FROM birthdays
WHERE name LIKE '%রাহিম%' OR MONTH(birth_date)=5;
# 🎂 Birthday Management System




