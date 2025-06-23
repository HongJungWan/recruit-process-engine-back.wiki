### 1. 기본 인증 (Auth)

| Method | Path                     | 설명                         | Request                                    | Response                                      |
| ------ | ------------------------ | ---------------------------- | ------------------------------------------ | --------------------------------------------- |
| POST   | `/api/v1/auth/login`     | 로그인 → 세션/토큰 발급      | `{ login_id: string, password: string }`   | `{ session_token: string, user: { user_id: number, … } }` |
| DELETE | `/api/v1/auth/logout`    | 로그아웃 → 세션 무효화       | Header: `Authorization: Bearer <token>`    | `204 No Content`                              |

<br><br>

### 2. 사용자 & 그리드 설정

| Method | Path                                                    | 설명                   | Request                                           | Response                                                         |
| ------ | ------------------------------------------------------- | ---------------------- | ------------------------------------------------- | ---------------------------------------------------------------- |
| GET    | `/api/v1/users`                                         | 사용자 목록 조회        | `?role=부서장` 등                                 | `[{ user_id: number, name: string, role: string }, …]`            |
| GET    | `/api/v1/users/grid-preferences`                     | 내 그리드 설정 조회     | —                                                 | `[{ preference_id: number, grid_name: string, config: JSON }, …]` |
| POST   | `/api/v1/users/grid-preferences`                     | 내 그리드 설정 저장     | `{ grid_name: string, config: JSON }`             | `{ preference_id: number, grid_name: string, config: JSON }`      |
| PUT    | `/api/v1/users/grid-preferences/{preference_id}`     | 내 그리드 설정 수정     | `{ config: JSON }`                                | `{ preference_id: number, grid_name: string, config: JSON }`      |
| DELETE | `/api/v1/users/grid-preferences/{preference_id}`     | 내 그리드 설정 삭제     | —                                                 | `204 No Content`                                                 |

<br><br>

### 3. 이메일 템플릿 & 발송 이력

| Method | Path                                    | 설명                         | Request                                                                                           | Response                                                      |
| ------ | --------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| GET    | `/api/v1/email-templates`               | 템플릿 전체 조회             | —                                                                                                 | `[{ template_id: number, name: string, config: JSON, … }, …]` |
| GET    | `/api/v1/email-templates/{template_id}` | 템플릿 단건 조회             | —                                                                                                 | `{ template_id: number, name: string, config: JSON, … }`      |
| POST   | `/api/v1/email-templates`               | 템플릿 생성                  | `{ name: string, config: JSON }`                                                                  | `{ template_id: number, name: string, config: JSON }`         |
| PUT    | `/api/v1/email-templates/{template_id}` | 템플릿 수정                  | `{ name?: string, config?: JSON }`                                                                | `{ template_id: number, name: string, config: JSON }`         |
| DELETE | `/api/v1/email-templates/{template_id}` | 템플릿 삭제                  | —                                                                                                 | `204 No Content`                                              |
| POST   | `/api/v1/email-history`                 | 메일 발송 (이력 등록)        | `{ template_id: number, user_id?: number, applicant_id?: number, offer_id?: number, title: string, body: string }` | `{ email_id: number, sent_at: timestamp }`                    |
| GET    | `/api/v1/email-history`                 | 발송 이력 전체 조회          | `?applicant_id=&offer_id=&page=&size=`                                                            | `[{ email_id: number, title: string, sent_at: timestamp }, …]` |
| GET    | `/api/v1/email-history/{email_id}`      | 발송 이력 단건 조회          | —                                                                                                 | `{ email_id: number, title: string, body: string, sent_at: timestamp }` |

<br><br>

### 4. 지원자 (Applicant)

| Method | Path                                    | 설명                                | Request                               | Response                                                        |
| ------ | --------------------------------------- | ----------------------------------- | ------------------------------------- | --------------------------------------------------------------- |
| GET    | `/api/v1/applicants`                    | 전체 지원자 조회 (페이징·필터링)    | `?page=1&size=15&stage=&keyword=`     | `{ total: number, page: number, size: number, items: [ { application_id: number, … } ] }` |
| GET    | `/api/v1/applicants/{application_id}`   | 단건 지원자 조회                    | —                                     | `{ application_id: number, …, current_stage: string, … }`      |
| PATCH  | `/api/v1/applicants/{application_id}/stage` | 단건 단계 변경                     | `{ stage: string, reason?: string }` | `{ application_id: number, old_stage: string, new_stage: string, updated_at: timestamp }` |
| POST   | `/api/v1/applicants/stages/bulk-update` | 다중 지원자 일괄 단계 변경          | `{ ids: number[], stage: string, reason?: string }`                                 | `{ updated: number }`                                             |
| GET    | `/api/v1/applicants/{application_id}/history` | 지원자 전 단계 이력 조회          | —                                     | `[{ history_id: number, stage: string, status: string, created_at: timestamp, … }]` |

<br><br>

### 5. 오퍼 (Offer) & 전자 결재

| Method | Path                                                | 설명                                  | Request                                                                                             | Response                                                                |
| ------ | --------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| POST   | `/api/v1/offers`                                    | 오퍼 생성                             | `{ application_id: number, position: string, salary: number, start_date: date, location: string, benefits: string, letter_content: string }` | `{ offer_id: number, status: "APPROVAL_PENDING", … }`                  |
| GET    | `/api/v1/offers`                                    | 오퍼 목록 조회                        | `?page=&size=&status=`                                                                             | `{ total: number, items: [ { offer_id: number, … } ] }`               |
| GET    | `/api/v1/offers/{offer_id}`                         | 단건 오퍼 조회                        | —                                                                                                  | `{ offer_id: number, approvers: [ { user_id: number, status: string, … } ], status: string }` |
| GET    | `/api/v1/offers/{offer_id}/approvals`               | 오퍼 승인권자 상태·이력 조회          | —                                                                                                  | `[ { approval_id: number, approver_id: number, status: string, comment?: string, … } ]` |
| POST   | `/api/v1/offers/{offer_id}/approvals`               | 전자 결재 요청 (동시 요청)            | `{ approver_ids: number[] }`                                                                        | `[ { approval_id: number, approver_id: number, … } ]`                  |
| PUT    | `/api/v1/offers/{offer_id}/approvals/{approval_id}` | 개별 결재 처리 (승인·거절·코멘트)     | `{ status: "APPROVED" \| "REJECTED", comment?: string }`                                            | `{ approval_id: number, status: string, decided_at: timestamp }`       |
| POST   | `/api/v1/offers/{offer_id}/send`                    | 오퍼 메일 전송                        | Header: `Authorization: Bearer <token>`                                                             | `{ email_history_id: number, sent_at: timestamp }`                     |
