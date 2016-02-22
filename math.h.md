### Primitives:
* ceil / ceilf / ceill
* copysign / copysignf / copysignl
* fabs / fabsf / fabsl
* floor / floorf/ floorl
* fmax / fmaxf / fmaxl
* fmin / fminf / fminl
* nearbyint / nearbyintf / nearbyintl
* ~~round / roundf / roundl~~
* sqrt / sqrtf / sqrtl
* trunc / truncf / truncl

### Stubs:
* Trigonometric functions
 * acos, acosf, acosl
 * acosh, acoshf, acoshl
 * asin, asinf, asinl
 * asinh, asinhf, asinhl
 * atan, atanf, atanl
 * atan2, atan2f, atan2l
 * atanh, atanhf, atanhl
 * cos, cosf, cosl
 * cosh, coshf, coshl
 * sin, sinf, sinl
 * sinh, sinhf, sinhl
 * tan, tanf, tanl
 * tanh, tanhf, tanhl
* Exponential and logarithmic functions
 * ~~cbrt, cbrtf, cbrtl~~
 * ~~exp, expf, expl~~
 * ~~exp2, exp2f, exp2l~~
 * ~~expm1, expm1f, expm1l~~
 * log, logf, logl
 * log10, log10f, log10l
 * ~~log1p, log1pf, log1pl~~
 * log2, log2f, log2l
 * pow, powf, powl

### Wrappers:
    double cbrt(double x) {
        return copysign(pow(fabs(x), 1.0/3.0), x);
    }
    float cbrtf(float x) {
        return copysignf(powf(fabsf(x), 1.0/3.0), x);
    }
    double exp(double x) {
        return pow(M_E, x);
    }
    float exp(float x) {
        return powf(M_E, x);
    }
    double exp2(double x) {
        return pow(2, x);
    }
    float exp2(float x) {
        return powf(2, x);
    }
    double expm1(double x) {
        return pow(M_E, x) - 1;
    }
    float expm1(float x) {
        return powf(M_E, x) - 1;
    }
    double log1p(double x) {
        return log(x + 1);
    }
    float log1pf(float x) {
        return logf(x + 1);
    }
    void sincos(double x, double *s, double *c) {
        *s = sin(x);
        *c = cos(x);
    }
    void sincosf(float x, float *s, float *c) {
        *s = sinf(x);
        *c = cosf(x);
    }
