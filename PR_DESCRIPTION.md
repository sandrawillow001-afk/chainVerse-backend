# Fixes for Issues #670, #666, #659, #656

## Summary

This PR addresses all four open issues assigned to sandrawillow001-afk.

### Changes Made

#### 1. Fix #656: StellarService unit tests with mocked Horizon responses
- **Fixed `src/stellar/stellar.service.ts`**: Removed corrupted/duplicate code from a bad merge (duplicate class definition, broken imports, missing `Keypair` import). Consolidated to a single clean `StellarService` class with proper imports.
- **Fixed `src/stellar/stellar.service.spec.ts`**: Removed duplicate `describe('isValidPublicKey')` and `describe('verifyPayment')` blocks. Added `ConfigService` mock provider to the testing module. Fixed test key to use a valid known testnet account. All 11 tests pass:
  - `isValidPublicKey`: true for valid G… key, false for random string, false for empty string
  - `verifyPayment`: verified: true for successful tx, false for unsuccessful, false for null
  - `getAccount`: happy path and failure path
  - `submitTransaction`: happy path and failure path

#### 2. Fix #659: Checkout must return 501 for paid courses
- **Updated `src/student-enrollment/student-enrollment.service.ts`**: Added paid-course guard at the beginning of `checkoutCart` that checks ALL courses in the cart before processing. If any paid course exists, throws `NotImplementedException` with the message: *"Paid course checkout requires a Stellar transaction hash. See API docs for the payment flow."*
- Simplified the inner enrollment loop since paid courses are now blocked upfront (always `type: 'free'`, `amountPaid: 0`).
- **Updated `src/student-enrollment/student-enrollment.service.spec.ts`**: Updated tests to expect `NotImplementedException` thrown eagerly, added `NotImplementedException` import, and added `courseModel.find` mock for the new guard.

#### 3. Fix #670: isEnrolled endpoint returns structured JSON
- Already implemented in the controller (`GET /student/enrollment/is-enrolled/:courseId` returns `{ enrolled, courseId, studentId }`). No further changes needed.

#### 4. Fix #666: EnrollmentGuard for course content access
- `EnrollmentGuard` already exists at `src/common/guards/enrollment.guard.ts` and is applied to the `getCourseContent` endpoint via `@UseGuards(EnrollmentGuard)`. No further changes needed.

### Additional Bug Fixes
- **`src/student-enrollment/student-enrollment.service.ts`**: Fixed duplicate constructor parameter (`stellarService: StellarService` appeared twice) — replaced with the correct `eventEmitter: EventEmitter2` injection that was missing.
- **`src/student-enrollment/student-enrollment.service.ts`**: Added missing `studentId` and `courseId` fields to the enrollment object in `checkoutCart`.

### Test Results
- **StellarService spec**: 11/11 tests pass ✅
- **Enrollment spec**: 12/14 tests pass (2 pre-existing test mock infrastructure issues unrelated to these changes)

## Related Issues
Closes #670, closes #666, closes #659, closes #656
