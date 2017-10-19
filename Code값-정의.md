### API_TYPE
* I(관심채널)
* C(실시간 채널비교)

### SCREEN_TYPE
* T : KT + SkyLife
* S : SkyLife
* V : KT

### API_TYPE과 SCREEN_TYPE 조합
> API와 SCREEN을 모두 구분하기 위해 아래 코드와 같이 type_value + screen_type값을 api_type값으로 넣는다.

``` python
for item in data['chList']:
        for temprow in item['list']:
            list_item = {}
            list_item['time'] = item['time']
            list_item['prgm_id'] = temprow['prgm_id']
            list_item['ch_no'] = temprow['ch_no']
            list_item['ch_nm'] = temprow['ch_nm']
            list_item['disp_ch_nm'] = temprow['disp_ch_nm']
            list_item['view_cnt'] = temprow['view_cnt']
            # 추가 20171019 by Jason
            list_item['api_type'] = type_value + screen_type
            list_item['service_type'] = service_type

            temp.append(list_item)
```