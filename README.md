# Lab14
Код:
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h>
#include <float.h>
#include <windows.h>

#define MAX_CAPACITY 100
#define EPSILON 1e-4

double* fill_values(double* base_ptr, int count) {
    for (int idx = 0; idx < count; idx++) {
        double arg = 1.0 + idx * 0.5;
        base_ptr[idx] = arg * arg - 4.0 * arg + 2.0;
    }
    return base_ptr;
}

int print_values(const double* base_ptr, int count) {
    printf("\nСодержимое массива:\n");
    for (int idx = 0; idx < count; idx++) {
        printf("  [%d] = %.2lf\n", idx, base_ptr[idx]);
    }
    return count;
}

double* scale_values(double* base_ptr, int count) {
    for (int idx = 0; idx < count; idx++) {
        base_ptr[idx] *= 2.0;
    }
    return base_ptr;
}

double range_sum(const double* base_ptr, int start_idx, int end_idx) {
    double total = 0.0;
    for (int idx = start_idx; idx <= end_idx; idx++) {
        total += base_ptr[idx];
    }
    return total;
}

int search_value(const double* base_ptr, int count, double target) {
    for (int idx = 0; idx < count; idx++) {
        if (fabs(base_ptr[idx] - target) < EPSILON) {
            return idx;
        }
    }
    return -1;
}

double max_on_parity_positions(const double* base_ptr, int count, int parity_type, int* out_index) {
    int best_idx = -1;
    double best_val = -DBL_MAX;

    if (base_ptr == NULL || count <= 0 || (parity_type != 0 && parity_type != 1)) {
        if (out_index != NULL) {
            *out_index = -1;
        }
        return best_val;
    }

    for (int idx = 0; idx < count; idx++) {
        int is_odd_idx = idx % 2;
        if (is_odd_idx == parity_type) {
            if (best_idx == -1 || base_ptr[idx] > best_val) {
                best_val = base_ptr[idx];
                best_idx = idx;
            }
        }
    }

    if (out_index != NULL) {
        *out_index = best_idx;
    }
    return best_val;
}

int main(void) {
    SetConsoleOutputCP(65001);

    double buffer[MAX_CAPACITY];
    int active_len = 0;

    printf("Введите размер массива (от 1 до %d) > ", MAX_CAPACITY);
    if (scanf("%d", &active_len) != 1 || active_len <= 0 || active_len > MAX_CAPACITY) {
        printf("Ошибка: некорректный размер массива!\n");
        return 1;
    }

    printf("\n=== ЗАДАНИЕ 1 ===\n");
    fill_values(buffer, active_len);
    print_values(buffer, active_len);

    printf("\nПосле удвоения (scale_values):");
    scale_values(buffer, active_len);
    print_values(buffer, active_len);

    printf("\n=== ЗАДАНИЕ 2 ===\n");
    int left_bound = 0;
    int right_bound = 0;
    printf("Введите границы [left right] (0..%d): ", active_len - 1);
    if (scanf("%d %d", &left_bound, &right_bound) == 2 &&
        left_bound >= 0 && right_bound < active_len && left_bound <= right_bound) {
        double segment_sum = range_sum(buffer, left_bound, right_bound);
        printf("Сумма элементов [%d..%d] = %.2lf\n", left_bound, right_bound, segment_sum);
    } else {
        printf("Некорректные границы диапазона!\n");
    }

    double query = 0.0;
    printf("\nВведите значение для поиска: ");
    if (scanf("%lf", &query) == 1) {
        int found_pos = search_value(buffer, active_len, query);
        if (found_pos != -1) {
            printf("Значение %.2lf найдено по индексу %d\n", query, found_pos);
        } else {
            printf("Значение %.2lf не найдено (-1)\n", query);
        }
    }

    printf("\n=== ЗАДАНИЕ 3 (Вариант 10) ===\n");
    int mode = 0;
    printf("Выберите позиции (0 - чётные индексы, 1 - нечётные индексы): ");
    if (scanf("%d", &mode) == 1) {
        int max_idx = -1;
        double max_val = max_on_parity_positions(buffer, active_len, mode, &max_idx);
        if (max_idx != -1) {
            printf("Максимум на %s позициях: %.2lf (индекс %d)\n",
                   mode == 0 ? "чётных" : "нечётных", max_val, max_idx);
        } else {
            printf("Не удалось определить максимум (проверьте параметр type).\n");
        }
    }

    printf("\n=== ДЗ (Вариант 10) ===\n");
    for (int t = 0; t <= 1; t++) {
        int pos = -1;
        double val = max_on_parity_positions(buffer, active_len, t, &pos);
        if (pos != -1) {
            printf("Режим %d (%s): max = %.2lf на индексе [%d]\n",
                   t, t == 0 ? "чётные" : "нечётные", val, pos);
        } else {
            printf("Режим %d: элементов нет\n", t);
        }
    }

    return 0;
}
