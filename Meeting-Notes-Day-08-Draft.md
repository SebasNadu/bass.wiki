## Agenda

- Progress check on feature implementation
	- Progress check on implementation `tag` with `meal` and `member` relationship by Bo & Alex 
		- `tag` entity is merged
			- however, there are no relationships with `member`
		- in progress for connecting with `member`
	- Progress check on `meal` by Alex
		- `meal` is merged, and connected with `tag` in relationship
	- Progress check on implementation `coupon` with `member` relationship by Alex
		- `coupon` entity is merged
	- Progress check on implementation `achievement` with `member` and `coupon` relationship by Sebas
		- impl is done on `achievement` and `coupon`
		- in progress of making connection with `member`
	- Progress check on implementation `day` with `member` relationship by San
		- impl for entity is done on `day`
			- however, working on service layer and exception handling
		- in progress of making connection with `member`
- Consolidate merge for features developed until now
	- PR to `dev` for features related with `member`
	- San's proposal
		- Merge features to `dev` branch for `meal`, `tag`, `day`, `member`, `coupon` in a consolidated PR
- Apply `BigDecimal` and `logging`, as individual level domain by domain
	- e.g., Alex - coupone, San - day, Sebas - achievement , etc.
		- Apply `BigDecimal` over `Double` for a data type 
		- Apply and refine a logging strategy (including log levels with `info`, `warn`, `error`)
- Prepare Friday Sprint 2 Review

---

**Sprint 2**

- [ ] Implement core features (2–3 essential API endpoints)
- [x] Document APIs (with tools like Swagger, ideally automated)
- [ ] Define and apply a logging strategy (including log levels such as `info`, `warn`, `error`)
- [ ] Deploy the service to a production server (with HTTPS and custom domain)
	- [x] deployment pipeline
	- [x] instance
	- [x] load balancer
	- [ ] dev-database
	- [ ] HTTPS
	- [ ] domain
- [ ] Set up the production database environment and define a policy to prevent accidental table drops
	- another dbuser for application, which do NOT have DROP permission
- [ ] Integrate simple monitoring tools or add log-based observability metrics
