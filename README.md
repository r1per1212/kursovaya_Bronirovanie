# kursovaya_Bronirovanie
Mainwindow.h
#ifndef MAINWINDOW_H
#define MAINWINDOW_H
 
#include <QCalendarWidget>
#include <QComboBox>
#include <QMainWindow>
#include <QSpinBox>
#include <QSqlQueryModel>
#include <QTableView>
 
class MainWindow : public QMainWindow
{
   Q_OBJECT
 
public:
   explicit MainWindow(QWidget *parent = nullptr);
 
private slots:
   void refreshRooms();
   void refreshBookings();
   void onAddRoom();
   void onDeleteRoom();
   void onBookRoom();
   void onCancelBooking();
 
private:
   bool initDatabase();
   void setupUi();
   void loadBuildings();
   int selectedId(QTableView *table) const;
 
   QCalendarWidget *calendar;
   QComboBox *buildingBox;
   QSpinBox *capacitySpin;
   QTableView *roomsTable;
   QTableView *bookingsTable;
   QSqlQueryModel *roomsModel;
   QSqlQueryModel *bookingsModel;
};
 
#endif // MAINWINDOW_H
Main.cpp
#include "mainwindow.h"
 
#include <QApplication>
 
int main(int argc, char *argv[])
{
   QApplication a(argc, argv);
   a.setStyle("Fusion");
   a.setStyleSheet(
       "QWidget { font-size: 13px; }"
       "QPushButton { padding: 6px 12px; }"
       "QPushButton#bookBtn { background-color: #2b6cb0; color: white; font-weight: bold; }"
       "QPushButton#bookBtn:hover { background-color: #2c5282; }"
       );
 
   MainWindow w;
   w.show();
 
   return a.exec();
}
Mainwindow.cpp
#include "mainwindow.h"
 
#include <QCoreApplication>
#include <QDate>
#include <QDateEdit>
#include <QDialog>
#include <QDialogButtonBox>
#include <QFormLayout>
#include <QFrame>
#include <QGridLayout>
#include <QHBoxLayout>
#include <QHeaderView>
#include <QLabel>
#include <QLineEdit>
#include <QMessageBox>
#include <QPushButton>
#include <QSqlDatabase>
#include <QSqlError>
#include <QSqlQuery>
#include <QStatusBar>
#include <QTabWidget>
#include <QTime>
#include <QTimeEdit>
#include <QVBoxLayout>
 
MainWindow::MainWindow(QWidget *parent)
   : QMainWindow(parent)
{
   setWindowTitle("Бронирование аудиторий в университете");
   resize(1080, 680);
 
   if (!initDatabase())
       exit(1);
 
   setupUi();
   loadBuildings();
   refreshRooms();
}
 
bool MainWindow::initDatabase()
{
   QSqlDatabase db = QSqlDatabase::addDatabase("QSQLITE");
   db.setDatabaseName(QCoreApplication::applicationDirPath() + "/booking.db");
 
   if (!db.open()) {
       QMessageBox::critical(this, "Ошибка БД", "Не удалось открыть базу данных:\n" + db.lastError().text());
       return false;
   }
 
   QSqlQuery q;
   q.exec("PRAGMA foreign_keys = ON");
 
   bool ok = q.exec(
       "CREATE TABLE IF NOT EXISTS rooms ("
       "  id INTEGER PRIMARY KEY AUTOINCREMENT,"
       "  name TEXT NOT NULL,"
       "  building TEXT NOT NULL,"
       "  capacity INTEGER NOT NULL,"
       "  type TEXT NOT NULL"
       ")"
       );
 
   if (ok) {
       ok = q.exec(
           "CREATE TABLE IF NOT EXISTS bookings ("
           "  id INTEGER PRIMARY KEY AUTOINCREMENT,"
           "  room_id INTEGER NOT NULL,"
           "  date TEXT NOT NULL,"
           "  start_time TEXT NOT NULL,"
           "  end_time TEXT NOT NULL,"
           "  person TEXT NOT NULL,"
           "  purpose TEXT,"
           "  FOREIGN KEY (room_id) REFERENCES rooms(id) ON DELETE CASCADE"
           ")"
           );
   }
 
   if (!ok) {
       QMessageBox::critical(this, "Ошибка БД", "Не удалось создать таблицы:\n" + q.lastError().text());
       return false;
   }
 
   // Заполняем тестовыми аудиториями при первом запуске
   q.exec("DELETE FROM rooms"); // <-- добавить на один запуск
   q.exec("SELECT COUNT(*) FROM rooms");
   if (q.next() && q.value(0).toInt() == 0) {
       q.exec("INSERT INTO rooms (name, building, capacity, type) VALUES "
              "('101', 'Главный корпус', 120, 'Лекционная'),"
              "('205', 'Главный корпус', 30, 'Семинарская'),"
              "('312', 'Главный корпус', 24, 'Компьютерный класс'),"
              "('Б-14', 'Корпус АТИ', 60, 'Лекционная'),"
              "('Б-22', 'Корпус АТИ', 18, 'Лаборатория'),"
              "('Л-1', 'Политехнический корпус', 20, 'Лаборатория')");
   }
 
   return true;
}
 
void MainWindow::setupUi()
{
   QWidget *central = new QWidget(this);
   QHBoxLayout *mainLayout = new QHBoxLayout(central);
   mainLayout->setContentsMargins(12, 12, 12, 12);
   mainLayout->setSpacing(12);
 
   // Левая панель с календарём и фильтрами
   QFrame *leftPanel = new QFrame(central);
   leftPanel->setFrameShape(QFrame::StyledPanel);
   leftPanel->setFixedWidth(290);
 
   QVBoxLayout *leftLayout = new QVBoxLayout(leftPanel);
   leftLayout->setSpacing(8);
 
   calendar = new QCalendarWidget(leftPanel);
   calendar->setGridVisible(true);
   calendar->setVerticalHeaderFormat(QCalendarWidget::NoVerticalHeader);
 
   buildingBox = new QComboBox(leftPanel);
 
   capacitySpin = new QSpinBox(leftPanel);
   capacitySpin->setRange(0, 500);
   capacitySpin->setSingleStep(5);
   capacitySpin->setSuffix(" мест");
 
   QPushButton *addRoomBtn = new QPushButton("Добавить аудиторию", leftPanel);
   QPushButton *delRoomBtn = new QPushButton("Удалить аудиторию", leftPanel);
   QPushButton *aboutBtn   = new QPushButton("О курсовой работе", leftPanel);
 
   leftLayout->addWidget(new QLabel("<b>Дата</b>", leftPanel));
   leftLayout->addWidget(calendar);
   leftLayout->addSpacing(6);
   leftLayout->addWidget(new QLabel("<b>Фильтры</b>", leftPanel));
   leftLayout->addWidget(new QLabel("Корпус:", leftPanel));
   leftLayout->addWidget(buildingBox);
   leftLayout->addWidget(new QLabel("Мин. вместимость:", leftPanel));
   leftLayout->addWidget(capacitySpin);
   leftLayout->addStretch();
   leftLayout->addWidget(addRoomBtn);
   leftLayout->addWidget(delRoomBtn);
   leftLayout->addWidget(aboutBtn);
 
   // Правая часть с таблицами
   QVBoxLayout *rightLayout = new QVBoxLayout;
   rightLayout->setSpacing(8);
 
   roomsModel = new QSqlQueryModel(this);
   roomsTable = new QTableView(central);
   roomsTable->setModel(roomsModel);
   roomsTable->setSelectionBehavior(QAbstractItemView::SelectRows);
   roomsTable->setSelectionMode(QAbstractItemView::SingleSelection);
   roomsTable->setEditTriggers(QAbstractItemView::NoEditTriggers);
   roomsTable->setAlternatingRowColors(true);
   roomsTable->verticalHeader()->hide();
   roomsTable->horizontalHeader()->setStretchLastSection(true);
 
   QPushButton *bookBtn = new QPushButton("Забронировать выбранную аудиторию", central);
   bookBtn->setObjectName("bookBtn");
 
   bookingsModel = new QSqlQueryModel(this);
   bookingsTable = new QTableView(central);
   bookingsTable->setModel(bookingsModel);
   bookingsTable->setSelectionBehavior(QAbstractItemView::SelectRows);
   bookingsTable->setSelectionMode(QAbstractItemView::SingleSelection);
   bookingsTable->setEditTriggers(QAbstractItemView::NoEditTriggers);
   bookingsTable->setAlternatingRowColors(true);
   bookingsTable->verticalHeader()->hide();
   bookingsTable->horizontalHeader()->setStretchLastSection(true);
 
   QPushButton *cancelBtn = new QPushButton("Отменить выбранную бронь", central);
 
   rightLayout->addWidget(new QLabel("<b>Аудитории</b>", central));
   rightLayout->addWidget(roomsTable, 3);
   rightLayout->addWidget(bookBtn);
   rightLayout->addSpacing(6);
   rightLayout->addWidget(new QLabel("<b>Бронирования на выбранную дату</b>", central));
   rightLayout->addWidget(bookingsTable, 2);
   rightLayout->addWidget(cancelBtn);
 
   mainLayout->addWidget(leftPanel);
   mainLayout->addLayout(rightLayout, 1);
   setCentralWidget(central);
 
   statusBar()->showMessage("Выберите аудиторию и дату для бронирования");
 
   connect(calendar, &QCalendarWidget::selectionChanged, this, &MainWindow::refreshRooms);
   connect(buildingBox, &QComboBox::currentIndexChanged, this, &MainWindow::refreshRooms);
   connect(capacitySpin, &QSpinBox::valueChanged, this, &MainWindow::refreshRooms);
   connect(roomsTable->selectionModel(), &QItemSelectionModel::currentRowChanged,
           this, &MainWindow::refreshBookings);
 
   connect(addRoomBtn, &QPushButton::clicked, this, &MainWindow::onAddRoom);
   connect(delRoomBtn, &QPushButton::clicked, this, &MainWindow::onDeleteRoom);
   connect(bookBtn, &QPushButton::clicked, this, &MainWindow::onBookRoom);
   connect(cancelBtn, &QPushButton::clicked, this, &MainWindow::onCancelBooking);
 
   // Окно справки о курсовом проекте (вкладочный формат)
   connect(aboutBtn, &QPushButton::clicked, this, [this]() {
       QDialog dlg(this);
       dlg.setWindowTitle("Справка о курсовом проекте");
       dlg.resize(650, 460);
       dlg.setStyleSheet(R"(
           QDialog {
               background-color: #F8FAFC;
               font-family: 'Segoe UI', Arial, sans-serif;
           }
           QFrame#topBanner {
               background-color: #1E293B;
               border-radius: 10px;
               padding: 16px 20px;
           }
           QTabWidget::pane {
               background-color: #FFFFFF;
               border: 1px solid #E2E8F0;
               border-radius: 10px;
               margin-top: -1px;
           }
           QTabBar::tab {
               background-color: #E2E8F0;
               color: #475569;
               padding: 8px 18px;
               margin-right: 4px;
               border-top-left-radius: 8px;
               border-top-right-radius: 8px;
               font-size: 13px;
               font-weight: 600;
           }
           QTabBar::tab:selected {
               background-color: #FFFFFF;
               color: #1D4ED8;
               border: 1px solid #E2E8F0;
               border-bottom: 1px solid #FFFFFF;
           }
           QFrame#accentCallout {
               background-color: #EFF6FF;
               border-left: 4px solid #2563EB;
               border-radius: 6px;
               padding: 12px 14px;
           }
           QFrame#infoBox {
               background-color: #F8FAFC;
               border: 1px solid #E2E8F0;
               border-radius: 8px;
               padding: 12px 14px;
           }
           QPushButton#okAboutBtn {
               background-color: #1E293B;
               color: #FFFFFF;
               border: none;
               border-radius: 7px;
               padding: 8px 22px;
               font-size: 13px;
               font-weight: 600;
           }
           QPushButton#okAboutBtn:hover {
               background-color: #334155;
           }
       )");
 
       QVBoxLayout *root = new QVBoxLayout(&dlg);
       root->setContentsMargins(16, 16, 16, 16);
       root->setSpacing(12);
 
       // Тёмная академическая шапка
       QFrame *banner = new QFrame(&dlg);
       banner->setObjectName("topBanner");
       QVBoxLayout *bannerLay = new QVBoxLayout(banner);
       bannerLay->setContentsMargins(0, 0, 0, 0);
       bannerLay->setSpacing(4);
 
       QLabel *badge = new QLabel("КУРСОВОЙ ПРОЕКТ  •  ООП I (C++17 / QT 6)", banner);
       badge->setStyleSheet("color: #93C5FD; font-size: 11px; font-weight: bold; letter-spacing: 0.5px;");
 
       QLabel *topic = new QLabel("«Разработка приложения для бронирования аудиторий в университете»", banner);
       topic->setStyleSheet("color: #FFFFFF; font-size: 16px; font-weight: bold;");
       topic->setWordWrap(true);
 
       bannerLay->addWidget(badge);
       bannerLay->addWidget(topic);
       root->addWidget(banner);
 
       QTabWidget *tabs = new QTabWidget(&dlg);
 
       // Вкладка 1: Обзор и актуальность
       {
           QWidget *tab1 = new QWidget();
           QVBoxLayout *lay1 = new QVBoxLayout(tab1);
           lay1->setContentsMargins(18, 18, 18, 18);
           lay1->setSpacing(14);
 
           QLabel *h1 = new QLabel("Назначение программы", tab1);
           h1->setStyleSheet("font-size: 14px; font-weight: bold; color: #0F172A;");
 
           QLabel *p1 = new QLabel(
               "Локальное рабочее место диспетчера учебного отдела или секретаря кафедры. "
               "Программа объединяет справочник аудиторного фонда и журнал заявок в единой базе SQLite (booking.db), "
               "позволяя мгновенно отбирать кабинеты по корпусу, вместимости и дате.",
               tab1
               );
           p1->setStyleSheet("font-size: 13px; color: #334155; line-height: 1.35;");
           p1->setWordWrap(true);
 
           QFrame *callout = new QFrame(tab1);
           callout->setObjectName("accentCallout");
           QVBoxLayout *cLay = new QVBoxLayout(callout);
           cLay->setContentsMargins(0, 0, 0, 0);
           cLay->setSpacing(4);
 
           QLabel *h2 = new QLabel("Актуальность разработки", callout);
           h2->setStyleSheet("font-size: 13px; font-weight: bold; color: #1D4ED8;");
 
           QLabel *p2 = new QLabel(
               "Помимо основного семестрового расписания в вузе ежедневно появляются разовые заявки: "
               "консультации перед экзаменами, пересдачи, научные семинары и собрания. При ручной записи в бумажный "
               "журнал или таблицы сложно отследить частичное наложение часов и быстро найти свободный кабинет. "
               "Автоматизация на C++ и Qt 6 исключает двойные брони без разворачивания отдельного сервера.",
               callout
               );
           p2->setStyleSheet("font-size: 13px; color: #1E3A8A;");
           p2->setWordWrap(true);
 
           cLay->addWidget(h2);
           cLay->addWidget(p2);
 
           lay1->addWidget(h1);
           lay1->addWidget(p1);
           lay1->addWidget(callout);
           lay1->addStretch();
           tabs->addTab(tab1, "Обзор и актуальность");
       }
 
       // Вкладка 2: Цель и задачи
       {
           QWidget *tab2 = new QWidget();
           QVBoxLayout *lay2 = new QVBoxLayout(tab2);
           lay2->setContentsMargins(18, 18, 18, 18);
           lay2->setSpacing(12);
 
           QFrame *goalBox = new QFrame(tab2);
           goalBox->setObjectName("accentCallout");
           QVBoxLayout *gLay = new QVBoxLayout(goalBox);
           gLay->setContentsMargins(0, 0, 0, 0);
           gLay->setSpacing(4);
 
           QLabel *gTitle = new QLabel("Цель курсового проекта", goalBox);
           gTitle->setStyleSheet("font-size: 13px; font-weight: bold; color: #1D4ED8;");
 
           QLabel *gText = new QLabel(
               "Создать автономное настольное приложение на C++17 и Qt 6 для учёта занятости аудиторий "
               "по датам, фильтрации помещений по корпусу и числу мест, регистрации заявок без конфликтов "
               "по времени и ведения актуального справочника аудиторного фонда.",
               goalBox
               );
           gText->setStyleSheet("font-size: 13px; color: #1E3A8A;");
           gText->setWordWrap(true);
 
           gLay->addWidget(gTitle);
           gLay->addWidget(gText);
           lay2->addWidget(goalBox);
 
           QLabel *tHeader = new QLabel("Решаемые задачи:", tab2);
           tHeader->setStyleSheet("font-size: 13px; font-weight: bold; color: #0F172A; margin-top: 2px;");
           lay2->addWidget(tHeader);
 
           const QStringList tasks = {
               "1. Изучить процесс диспетчеризации аудиторного фонда и сформулировать требования к интерфейсу.",
               "2. Обосновать выбор связки Qt 6 Widgets, встраиваемой СУБД SQLite и системы сборки CMake.",
               "3. Спроектировать реляционную схему booking.db (таблицы rooms и bookings) и алгоритм проверки пересечения временных интервалов.",
               "4. Реализовать экранные формы, SQL-запросы и многоступенчатую проверку ввода в Qt Creator, протестировать сборку."
           };
 
           for (const QString &item : tasks) {
               QLabel *lbl = new QLabel(item, tab2);
               lbl->setStyleSheet("font-size: 13px; color: #334155; padding-left: 4px;");
               lbl->setWordWrap(true);
               lay2->addWidget(lbl);
           }
 
           lay2->addStretch();
           tabs->addTab(tab2, "Цель и задачи");
       }
 
       // Вкладка 3: Объект, предмет и стек
       {
           QWidget *tab3 = new QWidget();
           QVBoxLayout *lay3 = new QVBoxLayout(tab3);
           lay3->setContentsMargins(18, 18, 18, 18);
           lay3->setSpacing(12);
 
           QGridLayout *grid = new QGridLayout();
           grid->setSpacing(12);
 
           auto makeColBox = [tab3](const QString &head, const QString &desc) {
               QFrame *box = new QFrame(tab3);
               box->setObjectName("infoBox");
               QVBoxLayout *bLay = new QVBoxLayout(box);
               bLay->setContentsMargins(0, 0, 0, 0);
               bLay->setSpacing(6);
 
               QLabel *t = new QLabel(head, box);
               t->setStyleSheet("font-size: 13px; font-weight: bold; color: #1D4ED8;");
 
               QLabel *d = new QLabel(desc, box);
               d->setStyleSheet("font-size: 13px; color: #334155;");
               d->setWordWrap(true);
 
               bLay->addWidget(t);
               bLay->addWidget(d);
               bLay->addStretch();
               return box;
           };
 
           grid->addWidget(makeColBox(
                               "Объект исследования",
                               "Процессы учёта занятости и оперативного распределения учебного аудиторного фонда вуза."
                               ), 0, 0);
 
           grid->addWidget(makeColBox(
                               "Предмет исследования",
                               "Механизмы ООП в C++17, архитектура Model-View (QSqlQueryModel + QTableView), "
                               "сигналы и слоты Qt, параметризованные SQL-запросы к SQLite."
                               ), 0, 1);
 
           lay3->addLayout(grid);
 
           QFrame *metaBox = new QFrame(tab3);
           metaBox->setObjectName("infoBox");
           QVBoxLayout *mLay = new QVBoxLayout(metaBox);
           mLay->setContentsMargins(0, 0, 0, 0);
           mLay->setSpacing(4);
 
           QLabel *stackLbl = new QLabel("<b>Технологии:</b> C++17  •  Qt 6 Widgets  •  Qt SQL (QSQLITE)  •  CMake", metaBox);
           stackLbl->setStyleSheet("font-size: 13px; color: #0F172A;");
 
           QLabel *authorLbl = new QLabel("<b>Выполнил:</b> студент 2 курса, Наурызбаев Е.А. ОП «Информационные системы», КУ им. Ш. Уалиханова, 2026 г.", metaBox);
           authorLbl->setStyleSheet("font-size: 13px; color: #475569;");
           authorLbl->setWordWrap(true);
 
           mLay->addWidget(stackLbl);
           mLay->addWidget(authorLbl);
           lay3->addWidget(metaBox);
 
           lay3->addStretch();
           tabs->addTab(tab3, "Объект и стек");
       }
 
       root->addWidget(tabs);
 
       QHBoxLayout *footer = new QHBoxLayout();
       footer->addStretch();
       QPushButton *closeBtn = new QPushButton("Закрыть", &dlg);
       closeBtn->setObjectName("okAboutBtn");
       connect(closeBtn, &QPushButton::clicked, &dlg, &QDialog::accept);
       footer->addWidget(closeBtn);
       root->addLayout(footer);
 
       dlg.exec();
   });
}
 
int MainWindow::selectedId(QTableView *table) const
{
   QModelIndex idx = table->currentIndex();
   if (!idx.isValid())
       return -1;
   return table->model()->index(idx.row(), 0).data().toInt();
}
 
void MainWindow::loadBuildings()
{
   QString current = buildingBox->currentData().toString();
 
   buildingBox->blockSignals(true);
   buildingBox->clear();
   buildingBox->addItem("Все корпуса", QString());
 
   QSqlQuery q("SELECT DISTINCT building FROM rooms ORDER BY building");
   while (q.next()) {
       QString b = q.value(0).toString();
       buildingBox->addItem(b, b);
   }
 
   int idx = buildingBox->findData(current);
   buildingBox->setCurrentIndex(idx >= 0 ? idx : 0);
   buildingBox->blockSignals(false);
}
 
void MainWindow::refreshRooms()
{
   int savedRoomId = selectedId(roomsTable);
   QString building = buildingBox->currentData().toString();
 
   QString sql = "SELECT r.id, r.name, r.building, r.capacity, r.type, "
                 "CASE WHEN COUNT(b.id) = 0 THEN 'Свободна' ELSE 'Броней: ' || COUNT(b.id) END "
                 "FROM rooms r "
                 "LEFT JOIN bookings b ON b.room_id = r.id AND b.date = :date "
                 "WHERE r.capacity >= :cap ";
   if (!building.isEmpty())
       sql += "AND r.building = :building ";
   sql += "GROUP BY r.id ORDER BY r.building, r.name";
 
   QSqlQuery q;
   q.prepare(sql);
   q.bindValue(":date", calendar->selectedDate().toString("yyyy-MM-dd"));
   q.bindValue(":cap", capacitySpin->value());
   if (!building.isEmpty())
       q.bindValue(":building", building);
   q.exec();
 
   roomsModel->setQuery(std::move(q));
   roomsModel->setHeaderData(1, Qt::Horizontal, "Аудитория");
   roomsModel->setHeaderData(2, Qt::Horizontal, "Корпус");
   roomsModel->setHeaderData(3, Qt::Horizontal, "Мест");
   roomsModel->setHeaderData(4, Qt::Horizontal, "Тип");
   roomsModel->setHeaderData(5, Qt::Horizontal, "Занятость на дату");
 
   roomsTable->setColumnHidden(0, true);
   roomsTable->horizontalHeader()->setSectionResizeMode(1, QHeaderView::ResizeToContents);
   roomsTable->horizontalHeader()->setSectionResizeMode(3, QHeaderView::ResizeToContents);
 
   // Возвращаем выделение на ранее выбранную строку после обновления запроса
   if (savedRoomId >= 0) {
       roomsTable->selectionModel()->blockSignals(true);
       for (int r = 0; r < roomsModel->rowCount(); ++r) {
           if (roomsModel->index(r, 0).data().toInt() == savedRoomId) {
               roomsTable->selectRow(r);
               break;
           }
       }
       roomsTable->selectionModel()->blockSignals(false);
   }
 
   refreshBookings();
}
 
void MainWindow::refreshBookings()
{
   int roomId = selectedId(roomsTable);
 
   QString sql = "SELECT b.id, r.name, b.start_time, b.end_time, b.person, b.purpose "
                 "FROM bookings b JOIN rooms r ON r.id = b.room_id "
                 "WHERE b.date = :date ";
   if (roomId >= 0)
       sql += "AND b.room_id = :room ";
   sql += "ORDER BY b.start_time, r.name";
 
   QSqlQuery q;
   q.prepare(sql);
   q.bindValue(":date", calendar->selectedDate().toString("yyyy-MM-dd"));
   if (roomId >= 0)
       q.bindValue(":room", roomId);
   q.exec();
 
   bookingsModel->setQuery(std::move(q));
   bookingsModel->setHeaderData(1, Qt::Horizontal, "Аудитория");
   bookingsModel->setHeaderData(2, Qt::Horizontal, "С");
   bookingsModel->setHeaderData(3, Qt::Horizontal, "До");
   bookingsModel->setHeaderData(4, Qt::Horizontal, "Кто бронирует");
   bookingsModel->setHeaderData(5, Qt::Horizontal, "Цель");
 
   bookingsTable->setColumnHidden(0, true);
   bookingsTable->horizontalHeader()->setSectionResizeMode(1, QHeaderView::ResizeToContents);
   bookingsTable->horizontalHeader()->setSectionResizeMode(2, QHeaderView::ResizeToContents);
   bookingsTable->horizontalHeader()->setSectionResizeMode(3, QHeaderView::ResizeToContents);
}
 
void MainWindow::onAddRoom()
{
   QDialog dlg(this);
   dlg.setWindowTitle("Новая аудитория");
   dlg.setMinimumWidth(340);
 
   QLineEdit *nameEdit = new QLineEdit(&dlg);
   nameEdit->setPlaceholderText("Например: 214");
 
   QLineEdit *buildingEdit = new QLineEdit(&dlg);
   buildingEdit->setPlaceholderText("Например: Главный корпус");
 
   QSpinBox *capSpin = new QSpinBox(&dlg);
   capSpin->setRange(1, 500);
   capSpin->setValue(30);
   capSpin->setSuffix(" мест");
 
   QComboBox *typeBox = new QComboBox(&dlg);
   typeBox->addItems({"Лекционная", "Семинарская", "Компьютерный класс", "Лаборатория"});
 
   QFormLayout *form = new QFormLayout;
   form->addRow("Номер / название:", nameEdit);
   form->addRow("Корпус:", buildingEdit);
   form->addRow("Вместимость:", capSpin);
   form->addRow("Тип:", typeBox);
 
   QDialogButtonBox *buttons = new QDialogButtonBox(QDialogButtonBox::Ok | QDialogButtonBox::Cancel, &dlg);
   buttons->button(QDialogButtonBox::Ok)->setText("Добавить");
   buttons->button(QDialogButtonBox::Cancel)->setText("Отмена");
   connect(buttons, &QDialogButtonBox::rejected, &dlg, &QDialog::reject);
 
   connect(buttons, &QDialogButtonBox::accepted, [&]() {
       QString name = nameEdit->text().trimmed();
       QString building = buildingEdit->text().trimmed();
 
       if (name.isEmpty() || building.isEmpty()) {
           QMessageBox::warning(&dlg, "Ошибка", "Заполните номер аудитории и корпус.");
           return;
       }
 
       QSqlQuery check;
       check.prepare("SELECT COUNT(*) FROM rooms WHERE LOWER(name) = LOWER(:n) AND LOWER(building) = LOWER(:b)");
       check.bindValue(":n", name);
       check.bindValue(":b", building);
       if (check.exec() && check.next() && check.value(0).toInt() > 0) {
           QMessageBox::warning(&dlg, "Ошибка", "Такая аудитория в этом корпусе уже есть.");
           return;
       }
 
       dlg.accept();
   });
 
   QVBoxLayout *layout = new QVBoxLayout(&dlg);
   layout->addLayout(form);
   layout->addWidget(buttons);
 
   if (dlg.exec() != QDialog::Accepted)
       return;
 
   QSqlQuery q;
   q.prepare("INSERT INTO rooms (name, building, capacity, type) VALUES (:name, :building, :cap, :type)");
   q.bindValue(":name", nameEdit->text().trimmed());
   q.bindValue(":building", buildingEdit->text().trimmed());
   q.bindValue(":cap", capSpin->value());
   q.bindValue(":type", typeBox->currentText());
 
   if (!q.exec()) {
       QMessageBox::critical(this, "Ошибка", "Не удалось добавить аудиторию.");
       return;
   }
 
   loadBuildings();
   refreshRooms();
   statusBar()->showMessage("Аудитория добавлена", 4000);
}
 
void MainWindow::onDeleteRoom()
{
   int id = selectedId(roomsTable);
   if (id < 0) {
       QMessageBox::information(this, "Удаление", "Выберите аудиторию в таблице.");
       return;
   }
 
   QMessageBox msg(QMessageBox::Question, "Удаление аудитории",
                   "Удалить выбранную аудиторию вместе со всеми её бронированиями?",
                   QMessageBox::Yes | QMessageBox::No, this);
   msg.button(QMessageBox::Yes)->setText("Да");
   msg.button(QMessageBox::No)->setText("Нет");
 
   if (msg.exec() != QMessageBox::Yes)
       return;
 
   QSqlQuery q;
   q.prepare("DELETE FROM rooms WHERE id = :id");
   q.bindValue(":id", id);
   q.exec();
 
   loadBuildings();
   refreshRooms();
   statusBar()->showMessage("Аудитория удалена", 4000);
}
 
void MainWindow::onBookRoom()
{
   int roomId = selectedId(roomsTable);
   if (roomId < 0) {
       QMessageBox::information(this, "Бронирование", "Сначала выберите аудиторию в таблице.");
       return;
   }
 
   int row = roomsTable->currentIndex().row();
   QString roomTitle = roomsModel->index(row, 1).data().toString() + " ("
                       + roomsModel->index(row, 2).data().toString() + ")";
 
   QDialog dlg(this);
   dlg.setWindowTitle("Новое бронирование");
   dlg.setMinimumWidth(360);
 
   QDateEdit *dateEdit = new QDateEdit(calendar->selectedDate(), &dlg);
   dateEdit->setCalendarPopup(true);
   dateEdit->setDisplayFormat("dd.MM.yyyy");
   dateEdit->setMinimumDate(QDate::currentDate());
 
   QTimeEdit *fromEdit = new QTimeEdit(QTime(9, 0), &dlg);
   fromEdit->setDisplayFormat("HH:mm");
 
   QTimeEdit *toEdit = new QTimeEdit(QTime(10, 30), &dlg);
   toEdit->setDisplayFormat("HH:mm");
 
   QLineEdit *personEdit = new QLineEdit(&dlg);
   personEdit->setPlaceholderText("Фамилия И.О. или группа");
 
   QLineEdit *purposeEdit = new QLineEdit(&dlg);
   purposeEdit->setPlaceholderText("Лекция, консультация, собрание...");
 
   QFormLayout *form = new QFormLayout;
   form->addRow("Аудитория:", new QLabel("<b>" + roomTitle + "</b>", &dlg));
   form->addRow("Дата:", dateEdit);
   form->addRow("Начало:", fromEdit);
   form->addRow("Конец:", toEdit);
   form->addRow("Кто бронирует:", personEdit);
   form->addRow("Цель:", purposeEdit);
 
   QDialogButtonBox *buttons = new QDialogButtonBox(QDialogButtonBox::Ok | QDialogButtonBox::Cancel, &dlg);
   buttons->button(QDialogButtonBox::Ok)->setText("Забронировать");
   buttons->button(QDialogButtonBox::Cancel)->setText("Отмена");
   connect(buttons, &QDialogButtonBox::rejected, &dlg, &QDialog::reject);
 
   connect(buttons, &QDialogButtonBox::accepted, [&]() {
       QDate d = dateEdit->date();
       QTime t1 = fromEdit->time();
       QTime t2 = toEdit->time();
 
       if (personEdit->text().trimmed().isEmpty()) {
           QMessageBox::warning(&dlg, "Ошибка", "Укажите, кто бронирует аудиторию.");
           return;
       }
       if (t1 >= t2) {
           QMessageBox::warning(&dlg, "Ошибка", "Время окончания должно быть позже начала.");
           return;
       }
       if (t1 < QTime(8, 0) || t2 > QTime(21, 0)) {
           QMessageBox::warning(&dlg, "Ошибка", "Аудитории доступны с 08:00 до 21:00.");
           return;
       }
       if (d == QDate::currentDate() && t2 <= QTime::currentTime()) {
           QMessageBox::warning(&dlg, "Ошибка", "Нельзя бронировать прошедшее время.");
           return;
       }
 
       // Проверка пересечения временных интервалов
       QSqlQuery check;
       check.prepare("SELECT COUNT(*) FROM bookings "
                     "WHERE room_id = :room AND date = :date "
                     "AND start_time < :to AND end_time > :from");
       check.bindValue(":room", roomId);
       check.bindValue(":date", d.toString("yyyy-MM-dd"));
       check.bindValue(":from", t1.toString("HH:mm"));
       check.bindValue(":to", t2.toString("HH:mm"));
       if (check.exec() && check.next() && check.value(0).toInt() > 0) {
           QMessageBox::warning(&dlg, "Занято", "На это время аудитория уже забронирована.");
           return;
       }
 
       dlg.accept();
   });
 
   QVBoxLayout *layout = new QVBoxLayout(&dlg);
   layout->addLayout(form);
   layout->addWidget(buttons);
 
   if (dlg.exec() != QDialog::Accepted)
       return;
 
   QSqlQuery q;
   q.prepare("INSERT INTO bookings (room_id, date, start_time, end_time, person, purpose) "
             "VALUES (:room, :date, :from, :to, :person, :purpose)");
   q.bindValue(":room", roomId);
   q.bindValue(":date", dateEdit->date().toString("yyyy-MM-dd"));
   q.bindValue(":from", fromEdit->time().toString("HH:mm"));
   q.bindValue(":to", toEdit->time().toString("HH:mm"));
   q.bindValue(":person", personEdit->text().trimmed());
   q.bindValue(":purpose", purposeEdit->text().trimmed());
 
   if (!q.exec()) {
       QMessageBox::critical(this, "Ошибка", "Не удалось сохранить бронирование.");
       return;
   }
 
   calendar->setSelectedDate(dateEdit->date());
   refreshRooms();
   statusBar()->showMessage("Бронирование сохранено", 4000);
}
 
void MainWindow::onCancelBooking()
{
   int id = selectedId(bookingsTable);
   if (id < 0) {
       QMessageBox::information(this, "Отмена брони", "Выберите запись в нижней таблице.");
       return;
   }
 
   QMessageBox msg(QMessageBox::Question, "Отмена брони",
                   "Отменить выбранное бронирование?",
                   QMessageBox::Yes | QMessageBox::No, this);
   msg.button(QMessageBox::Yes)->setText("Да");
   msg.button(QMessageBox::No)->setText("Нет");
 
   if (msg.exec() != QMessageBox::Yes)
       return;
 
   QSqlQuery q;
   q.prepare("DELETE FROM bookings WHERE id = :id");
   q.bindValue(":id", id);
   q.exec();
 
   refreshRooms();
   statusBar()->showMessage("Бронирование отменено", 4000);
}