# Visits and Schools



## 1. Pre-requisites 🎯
* **Attendance Module** for Attendance Report.
```bash
# To start the Attendance Module:
 cd packages/attendance
 yarn start
```
* **Assessment Module** for Assessment Report.
```bash
# To start the Attendance Module:
 cd packages/assessments
 yarn start
```
* [Enketo](https://github.com/SakshamHaryana-SE/enketo#readme) lego block for the collection of Question data.
```bash
# To start the Enketo:
cd enketo-express
docker run --name enketo-redis-main -p 6379:6379 -d redis
docker run --name enketo-redis-cache -p 6380:6379 -d redis
npm install
npm i -g grunt
grunt develop
```

## 2. Run it :checkered_flag:
```bash
 cd packages/visits
 yarn start
 cd packages/schools
 yarn start
```
It will run on the ports 3011 and 3012 respectively.

## 3. Flow 📜

<p>
<img src="https://user-images.githubusercontent.com/56133783/189835208-b2eaa8ee-5c68-4f26-91cf-812683e79ef2.png" height="500px">

<img src="https://user-images.githubusercontent.com/56133783/189837645-b89d8949-0f4f-4d1b-b42b-bb5c1aa7ef17.png" height="500px">

<img src="https://user-images.githubusercontent.com/56133783/189846019-49f096cd-6a4a-47ba-8a93-f42a24640efe.png" height="500px">

<img src="https://user-images.githubusercontent.com/56133783/189857659-4d427c1f-ccfb-412c-b7cc-2939cf866757.png" height="500px">

<img src="https://user-images.githubusercontent.com/56133783/189858491-50e1ec06-e7e3-40b5-b4f9-2e7329c0db2d.png" height="500px">

<img src="https://user-images.githubusercontent.com/56133783/189858497-8207d451-14f2-408d-aee4-d51aa8e068a7.png" height="500px">
</p>


## 4. Assumptions 💭

* The maximum length for any load more button is kept as 2. 
* Schools module will need a `schoolId` and school should be allocated to the mentor in case of a mentor role.
* Check at the front end, it will not display data of any school id and will give an error message
* In mentor, we can add data of teacher and school Id which do not belong to each other.

## 5. To do
- [ ] Need to add proper data for all the schools and visits.
- [ ] Deployment of Enketo forms needs to be done.
- [ ] Admin view of creating visits is required.
- [ ] Past Visit Details screen needs to be developed.
- [ ] 2 or 3 Admin configurations linkage is required at the frontend.
- [ ] Telemetry needs to be implemented.