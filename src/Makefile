CFLAGS = -Wall -Werror -Wextra -std=c11 -g
SOURCES = s21_abs.c s21_fabs.c s21_asin.c s21_acos.c s21_atan.c s21_ceil.c s21_sin.c s21_cos.c s21_tan.c s21_exp.c s21_pow.c s21_log.c s21_sqrt.c s21_fmod.c s21_floor.c 
OBJECTS = $(SOURCES:.c=.o)
TESTS = s21_math_tests.o
S21MATHLIB = s21_math.a
LDLIBS = -lm `pkg-config --cflags --libs check`

all: test

test: $(TESTS) add_coverage $(S21MATHLIB)
	gcc $(TESTS) $(S21MATHLIB) -o test $(CFLAGS) $(LDLIBS)
	rm -rf *.o 
	./test

$(TESTS): $(TESTS:.o=.c)
	gcc $(CFLAGS) -c $^  -o $@

$(S21MATHLIB): $(OBJECTS)
	gcc $(CFLAGS) -c $(SOURCES)
	ar rc $@ $^
	ranlib $@

style_check:
	clang-format -n -style=Google *.c *.h

style_format:
	clang-format -i -style=Google *.c *.h

cppcheck:
	cppcheck --enable=all --suppress=missingIncludeSystem *.c *.h

add_coverage:
	$(eval CFLAGS += --coverage)

rebuild: clean all

gcov_report: clean test $(TESTS)
	lcov -t "a.out" -o test.info -c -d .
	genhtml -o report test.info
	open ./report/index.html
	rm -rf test *.o *.a *gcda *gcno *info

clean:
	rm -rf test *.o *.a *.gch *.gcda report *.gcno *.info

.PHONY: all, test, style_check, style_format, add_coverage, rebuild, gcov_report, clean
