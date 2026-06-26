CC = gcc
CFLAGS = -Wall -Wextra -Werror -std=c11
GCOVFLAGS = -fprofile-arcs -ftest-coverage

STRING_SRC = my_string.c
SPRINTF_SRC = my_sprintf.c
SRC = $(STRING_SRC) $(SPRINTF_SRC)

STRING_OBJ = $(STRING_SRC:.c=.o)
SPRINTF_OBJ = $(SPRINTF_SRC:.c=.o)
OBJ = $(STRING_OBJ) $(SPRINTF_OBJ)

TEST_STRING_SRC = test_my_string.c
TEST_SPRINTF_SRC = test_my_sprintf.c
TEST_STRERROR_SRC = test_my_strerror.c
TEST_STRTOK_SRC = test_my_strtok.c

TEST_STRING_OBJ = $(TEST_STRING_SRC:.c=.o)
TEST_SPRINTF_OBJ = $(TEST_SPRINTF_SRC:.c=.o)
TEST_STRERROR_OBJ = $(TEST_STRERROR_SRC:.c=.o)
TEST_STRTOK_OBJ = $(TEST_STRTOK_SRC:.c=.o)

PKG_CONFIG := $(shell command -v pkg-config 2> /dev/null)
ifeq ($(PKG_CONFIG),)
	CHECK_CFLAGS =
	CHECK_LIBS =
else
	CHECK_CFLAGS = $(shell pkg-config --cflags check)
	CHECK_LIBS = $(shell pkg-config --libs check)
endif

my_string.a: $(OBJ)
	ar rcs my_string.a $(OBJ)

all: my_string.a

%.o: %.c my_string.h my_sprintf.h
	$(CC) $(CFLAGS) -c $< -o $@

test_my_string: $(OBJ) $(TEST_STRING_OBJ)
	$(CC) $(CFLAGS) $(CHECK_CFLAGS) -o $@ $^ $(CHECK_LIBS) -lm -pthread

test_my_sprintf: $(OBJ) $(TEST_SPRINTF_OBJ)
	$(CC) $(CFLAGS) $(CHECK_CFLAGS) -o $@ $^ $(CHECK_LIBS) -lm -pthread

test_my_strerror: $(OBJ) $(TEST_STRERROR_OBJ)
	$(CC) $(CFLAGS) $(CHECK_CFLAGS) -o $@ $^ $(CHECK_LIBS) -lm -pthread

test_my_strtok: $(OBJ) $(TEST_STRTOK_OBJ)
	$(CC) $(CFLAGS) $(CHECK_CFLAGS) -o $@ $^ $(CHECK_LIBS) -lm -pthread

test: test_my_string test_my_sprintf test_my_strerror test_my_strtok
	./test_my_string
	./test_my_sprintf
	./test_my_strerror
	./test_my_strtok

rebuild: clean all

run_tests: my_string.a test
	@echo "Все тесты выполнены успешно!"

gcov_report: clean
	@echo "Генерация отчета покрытия с lcov..."
	$(CC) $(CFLAGS) $(GCOVFLAGS) $(TEST_STRING_SRC) $(STRING_SRC) $(SPRINTF_SRC) -o test_my_string_coverage -lcheck -lsubunit -lm -pthread
	$(CC) $(CFLAGS) $(GCOVFLAGS) $(TEST_SPRINTF_SRC) $(STRING_SRC) $(SPRINTF_SRC) -o test_my_sprintf_coverage -lcheck -lsubunit -lm -pthread
	$(CC) $(CFLAGS) $(GCOVFLAGS) $(TEST_STRERROR_SRC) $(STRING_SRC) $(SPRINTF_SRC) -o test_my_strerror_coverage -lcheck -lsubunit -lm -pthread
	$(CC) $(CFLAGS) $(GCOVFLAGS) $(TEST_STRTOK_SRC) $(STRING_SRC) $(SPRINTF_SRC) -o test_my_strtok_coverage -lcheck -lsubunit -lm -pthread
	@echo "Запуск тестов с coverage..."
	./test_my_string_coverage
	./test_my_sprintf_coverage
	./test_my_strerror_coverage
	./test_my_strtok_coverage
	@echo "Создание HTML отчета с lcov..."
	lcov -t "my_string" -o coverage.info -c -d .
	genhtml -o ./report coverage.info
	@echo "Отчет создан в папке ./report"
	@echo "Для просмотра отчета:"
	@echo "Откройте файл: ./report/index.html"

clean:
	rm -f *.o *.a test_my_string test_my_sprintf test_my_strerror test_my_strtok
	rm -f test_*_coverage *.gcda *.gcno *.gcov coverage.info
	rm -rf ./report