# مكتبة growthbook للغة APL

مكتبة growthbook للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `growthbook`.

## التثبيت

```
عمار مكتبة تحميل growthbook
```

أو من داخل مشروعك:

```apl
استورد growthbook
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `growthbook`، فلازم تكون متسطبة:

```
pip install growthbook
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 211، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جروثبوك_بلوجينس_أساس_جروث_بوك_بلوجين` | `growthbook.plugins.base.GrowthBookPlugin` | دالة |
| `جروثبوك_بلوجينس_أساس_جروث_بوك_بلوجين_كلينوب` | `growthbook.plugins.base.GrowthBookPlugin.cleanup` | دالة |
| `جروثبوك_بلوجينس_أساس_جروث_بوك_بلوجين_هل_ينيتياليزيد` | `growthbook.plugins.base.GrowthBookPlugin.is_initialized` | دالة |
| `جروثبوك_بلوجينس_أساس_جروث_بوك_بلوجين_ينيتياليز` | `growthbook.plugins.base.GrowthBookPlugin.initialize` | دالة |
| `جروثبوك_بلوجينس_جروثبوك_تراكينج_جروث_بوك_تراكينج_بلوجين` | `growthbook.plugins.growthbook_tracking.GrowthBookTrackingPlugin` | دالة |
| `جروثبوك_بلوجينس_جروثبوك_تراكينج_جروث_بوك_تراكينج_بلوجين_كلينوب` | `growthbook.plugins.growthbook_tracking.GrowthBookTrackingPlugin.cleanup` | دالة |
| `جروثبوك_بلوجينس_جروثبوك_تراكينج_جروث_بوك_تراكينج_بلوجين_ينيتياليز` | `growthbook.plugins.growthbook_tracking.GrowthBookTrackingPlugin.initialize` | دالة |
| `جروثبوك_بلوجينس_جروثبوك_تراكينج_جروثبوك_تراكينج_بلوجين` | `growthbook.plugins.growthbook_tracking.growthbook_tracking_plugin` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_امسح_ريكويست_كونتيكست` | `growthbook.plugins.request_context.clear_request_context` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_ريكويست_كونتيكست_بلوجين` | `growthbook.plugins.request_context.RequestContextPlugin` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_ريكويست_كونتيكست_بلوجين_2` | `growthbook.plugins.request_context.request_context_plugin` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_ريكويست_كونتيكست_بلوجين_جلب_يكستراكتيد_اتريبوتيس` | `growthbook.plugins.request_context.RequestContextPlugin.get_extracted_attributes` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_ريكويست_كونتيكست_بلوجين_ينيتياليز` | `growthbook.plugins.request_context.RequestContextPlugin.initialize` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_ضبط_ريكويست_كونتيكست` | `growthbook.plugins.request_context.set_request_context` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_كلينت_سيد_اتريبوتيس` | `growthbook.plugins.request_context.ClientSideAttributes` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_كلينت_سيد_اتريبوتيس_2` | `growthbook.plugins.request_context.client_side_attributes` | دالة |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_كلينت_سيد_اتريبوتيس_إلى_قاموس` | `growthbook.plugins.request_context.ClientSideAttributes.to_dict` | دالة |
| `جروثبوك_جروثبوك_SSE_كلينت` | `growthbook.growthbook.SSEClient` | دالة |
| `جروثبوك_جروثبوك_SSE_كلينت_ديسكونيكت` | `growthbook.growthbook.SSEClient.disconnect` | دالة |
| `جروثبوك_جروثبوك_SSE_كلينت_كونيكت` | `growthbook.growthbook.SSEClient.connect` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك` | `growthbook.growthbook.GrowthBook` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_إيقاف_اوتو_ريفريش` | `growthbook.growthbook.GrowthBook.stopAutoRefresh` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_إيقاف_اوتو_ريفريش_2` | `growthbook.growthbook.GrowthBook.stop_auto_refresh` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_امسح_ديفيريد_تراكينج_كالس` | `growthbook.growthbook.GrowthBook.clear_deferred_tracking_calls` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_بدء_اوتو_ريفريش` | `growthbook.growthbook.GrowthBook.startAutoRefresh` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_بدء_اوتو_ريفريش_2` | `growthbook.growthbook.GrowthBook.start_auto_refresh` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_اتريبوتيس` | `growthbook.growthbook.GrowthBook.getAttributes` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_اتريبوتيس_2` | `growthbook.growthbook.GrowthBook.get_attributes` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_ديفيريد_تراكينج_كالس` | `growthbook.growthbook.GrowthBook.get_deferred_tracking_calls` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_ريموت_جمّع_يدس` | `growthbook.growthbook.GrowthBook.get_remote_group_ids` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_فيتور_قيمة` | `growthbook.growthbook.GrowthBook.getFeatureValue` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_فيتور_قيمة_2` | `growthbook.growthbook.GrowthBook.get_feature_value` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_فيتوريس` | `growthbook.growthbook.GrowthBook.getFeatures` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_فيتوريس_2` | `growthbook.growthbook.GrowthBook.get_features` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_كل_ريسولتس` | `growthbook.growthbook.GrowthBook.getAllResults` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_جلب_كل_ريسولتس_2` | `growthbook.growthbook.GrowthBook.get_all_results` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_حمّل_فيتوريس` | `growthbook.growthbook.GrowthBook.load_features` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_حمّل_فيتوريس_اسينك` | `growthbook.growthbook.GrowthBook.load_features_async` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ديستروي` | `growthbook.growthbook.GrowthBook.destroy` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ريفريش_ستيكي_بوكيتس` | `growthbook.growthbook.GrowthBook.refresh_sticky_buckets` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_سجل_يفينت` | `growthbook.growthbook.GrowthBook.log_event` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_سوبسكريب` | `growthbook.growthbook.GrowthBook.subscribe` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_شغّل` | `growthbook.growthbook.GrowthBook.run` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_اتريبوتيس` | `growthbook.growthbook.GrowthBook.setAttributes` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_اتريبوتيس_2` | `growthbook.growthbook.GrowthBook.set_attributes` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_بيلود` | `growthbook.growthbook.GrowthBook.set_payload` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_ريموت_جمّع_يدس` | `growthbook.growthbook.GrowthBook.set_remote_group_ids` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_فورسيد_فارياتيونس` | `growthbook.growthbook.GrowthBook.set_forced_variations` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_فورسيد_فيتوريس` | `growthbook.growthbook.GrowthBook.set_forced_features` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_فيتوريس` | `growthbook.growthbook.GrowthBook.setFeatures` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_فيتوريس_2` | `growthbook.growthbook.GrowthBook.set_features` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_ورل` | `growthbook.growthbook.GrowthBook.set_url` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_ضبط_يفينت_لوجير` | `growthbook.growthbook.GrowthBook.set_event_logger` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_هل_عند` | `growthbook.growthbook.GrowthBook.isOn` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_هل_عند_2` | `growthbook.growthbook.GrowthBook.is_on` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_هل_وف` | `growthbook.growthbook.GrowthBook.isOff` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_هل_وف_2` | `growthbook.growthbook.GrowthBook.is_off` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_يفال_فيتور` | `growthbook.growthbook.GrowthBook.evalFeature` | دالة |
| `جروثبوك_جروثبوك_جروث_بوك_يفال_فيتور_2` | `growthbook.growthbook.GrowthBook.eval_feature` | دالة |
| `جروثبوك_جروثبوك_ديكريبت` | `growthbook.growthbook.decrypt` | دالة |
| `جروثبوك_جروثبوك_ذاكرة_مؤقتة_ينتري` | `growthbook.growthbook.CacheEntry` | دالة |
| `جروثبوك_جروثبوك_ذاكرة_مؤقتة_ينتري_حدّث` | `growthbook.growthbook.CacheEntry.update` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري` | `growthbook.growthbook.FeatureRepository` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_أضف_فيتور_حدّث_رد_نداء` | `growthbook.growthbook.FeatureRepository.add_feature_update_callback` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_إيقاف_اوتو_ريفريش` | `growthbook.growthbook.FeatureRepository.stopAutoRefresh` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_إيقاف_باكجراوند_ريفريش` | `growthbook.growthbook.FeatureRepository.stop_background_refresh` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_احذف_فيتور_حدّث_رد_نداء` | `growthbook.growthbook.FeatureRepository.remove_feature_update_callback` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_امسح_ذاكرة_مؤقتة` | `growthbook.growthbook.FeatureRepository.clear_cache` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_بدء_اوتو_ريفريش` | `growthbook.growthbook.FeatureRepository.startAutoRefresh` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_بدء_باكجراوند_ريفريش` | `growthbook.growthbook.FeatureRepository.start_background_refresh` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_حمّل_فيتوريس` | `growthbook.growthbook.FeatureRepository.load_features` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_حمّل_فيتوريس_اسينك` | `growthbook.growthbook.FeatureRepository.load_features_async` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_ديكريبت_بيلود_سيكتيونس` | `growthbook.growthbook.FeatureRepository.decrypt_payload_sections` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_ديكريبت_ريسبونس` | `growthbook.growthbook.FeatureRepository.decrypt_response` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_ساف_ين_ذاكرة_مؤقتة` | `growthbook.growthbook.FeatureRepository.save_in_cache` | دالة |
| `جروثبوك_جروثبوك_فيتور_ريبوسيتوري_ضبط_ذاكرة_مؤقتة` | `growthbook.growthbook.FeatureRepository.set_cache` | دالة |
| `جروثبوك_جروثبوك_كلينت_باكوف_ستراتيجي` | `growthbook.growthbook_client.BackoffStrategy` | دالة |
| `جروثبوك_جروثبوك_كلينت_باكوف_ستراتيجي_التالي_تأخير` | `growthbook.growthbook_client.BackoffStrategy.next_delay` | دالة |
| `جروثبوك_جروثبوك_كلينت_باكوف_ستراتيجي_ريسيت` | `growthbook.growthbook_client.BackoffStrategy.reset` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت` | `growthbook.growthbook_client.GrowthBookClient` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_أضف_ريموت_سافيد_جراوبس` | `growthbook.growthbook_client.GrowthBookClient.add_remote_saved_groups` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_أغلق` | `growthbook.growthbook_client.GrowthBookClient.close` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_إنشاء_يفالواتيون_كونتيكست` | `growthbook.growthbook_client.GrowthBookClient.create_evaluation_context` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_بريلود_ريموت_يفال` | `growthbook.growthbook_client.GrowthBookClient.preload_remote_eval` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_جلب_فيتور_قيمة` | `growthbook.growthbook_client.GrowthBookClient.get_feature_value` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_ريدوك_بيلود` | `growthbook.growthbook_client.GrowthBookClient.reduce_payload` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_سجل_يفينت` | `growthbook.growthbook_client.GrowthBookClient.log_event` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_سوبسكريب` | `growthbook.growthbook_client.GrowthBookClient.subscribe` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_شغّل` | `growthbook.growthbook_client.GrowthBookClient.run` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_ضبط_بيلود` | `growthbook.growthbook_client.GrowthBookClient.set_payload` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_ضبط_فيتوريس` | `growthbook.growthbook_client.GrowthBookClient.set_features` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_ضبط_يفينت_لوجير` | `growthbook.growthbook_client.GrowthBookClient.set_event_logger` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_فلوش_ستيكي_بوكيت_سافيس` | `growthbook.growthbook_client.GrowthBookClient.flush_sticky_bucket_saves` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_هل_عند` | `growthbook.growthbook_client.GrowthBookClient.is_on` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_هل_وف` | `growthbook.growthbook_client.GrowthBookClient.is_off` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_يفال_فيتور` | `growthbook.growthbook_client.GrowthBookClient.eval_feature` | دالة |
| `جروثبوك_جروثبوك_كلينت_جروث_بوك_كلينت_ينيتياليز` | `growthbook.growthbook_client.GrowthBookClient.initialize` | دالة |
| `جروثبوك_جروثبوك_كلينت_سينجليتون_ميتا` | `growthbook.growthbook_client.SingletonMeta` | دالة |
| `جروثبوك_جروثبوك_كلينت_ضعيف_ريف_غلاف` | `growthbook.growthbook_client.WeakRefWrapper` | دالة |
| `جروثبوك_جروثبوك_كلينت_فيتور_ذاكرة_مؤقتة` | `growthbook.growthbook_client.FeatureCache` | دالة |
| `جروثبوك_جروثبوك_كلينت_فيتور_ذاكرة_مؤقتة_جلب_كورينت_حالة` | `growthbook.growthbook_client.FeatureCache.get_current_state` | دالة |
| `جروثبوك_جروثبوك_كلينت_فيتور_ذاكرة_مؤقتة_حدّث` | `growthbook.growthbook_client.FeatureCache.update` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري` | `growthbook.growthbook_client.EnhancedFeatureRepository` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_أضف_رد_نداء` | `growthbook.growthbook_client.EnhancedFeatureRepository.add_callback` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_إيقاف_ريفريش` | `growthbook.growthbook_client.EnhancedFeatureRepository.stop_refresh` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_احذف_رد_نداء` | `growthbook.growthbook_client.EnhancedFeatureRepository.remove_callback` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_بدء_فيتور_ريفريش` | `growthbook.growthbook_client.EnhancedFeatureRepository.start_feature_refresh` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_حمّل_فيتوريس_اسينك` | `growthbook.growthbook_client.EnhancedFeatureRepository.load_features_async` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_ريفريش_وبيراتيون` | `growthbook.growthbook_client.EnhancedFeatureRepository.refresh_operation` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_فلوش_ريموت_يفال_ذاكرة_مؤقتة` | `growthbook.growthbook_client.EnhancedFeatureRepository.flush_remote_eval_cache` | دالة |
| `جروثبوك_جروثبوك_كلينت_ينهانسيد_فيتور_ريبوسيتوري_فيتش_ريموت_يفال` | `growthbook.growthbook_client.EnhancedFeatureRepository.fetch_remote_eval` | دالة |
| `جروثبوك_جروثبوك_مجرد_فيتور_ذاكرة_مؤقتة` | `growthbook.growthbook.AbstractFeatureCache` | دالة |
| `جروثبوك_جروثبوك_مجرد_فيتور_ذاكرة_مؤقتة_امسح` | `growthbook.growthbook.AbstractFeatureCache.clear` | دالة |
| `جروثبوك_جروثبوك_مجرد_فيتور_ذاكرة_مؤقتة_جلب` | `growthbook.growthbook.AbstractFeatureCache.get` | دالة |
| `جروثبوك_جروثبوك_مجرد_فيتور_ذاكرة_مؤقتة_ضبط` | `growthbook.growthbook.AbstractFeatureCache.set` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_ستيكي_بوكيت_سيرفيك` | `growthbook.growthbook.InMemoryStickyBucketService` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_ستيكي_بوكيت_سيرفيك_جلب_اسيجنمينتس` | `growthbook.growthbook.InMemoryStickyBucketService.get_assignments` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_ستيكي_بوكيت_سيرفيك_ديستروي` | `growthbook.growthbook.InMemoryStickyBucketService.destroy` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_ستيكي_بوكيت_سيرفيك_ساف_اسيجنمينتس` | `growthbook.growthbook.InMemoryStickyBucketService.save_assignments` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_فيتور_ذاكرة_مؤقتة` | `growthbook.growthbook.InMemoryFeatureCache` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_فيتور_ذاكرة_مؤقتة_امسح` | `growthbook.growthbook.InMemoryFeatureCache.clear` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_فيتور_ذاكرة_مؤقتة_جلب` | `growthbook.growthbook.InMemoryFeatureCache.get` | دالة |
| `جروثبوك_جروثبوك_ين_ميموري_فيتور_ذاكرة_مؤقتة_ضبط` | `growthbook.growthbook.InMemoryFeatureCache.set` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_جلب_ريموت_سافيد_جراوبس` | `growthbook.remote_saved_groups.get_remote_saved_groups` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ريديس_ريسولفير` | `growthbook.remote_saved_groups.redis_resolver` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ريسولف_ريموت_جمّع_يدس` | `growthbook.remote_saved_groups.resolve_remote_group_ids` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ريموت_سافيد_جراوبس_ذاكرة_مؤقتة` | `growthbook.remote_saved_groups.RemoteSavedGroupsCache` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ريموت_سافيد_جراوبس_ذاكرة_مؤقتة_يملك_ريموت_جراوبس` | `growthbook.remote_saved_groups.RemoteSavedGroupsCache.has_remote_groups` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ريموت_سافيد_جمّع` | `growthbook.remote_saved_groups.RemoteSavedGroup` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_هل_ميسينج_ريموت_جمّع_يدس` | `growthbook.remote_saved_groups.is_missing_remote_group_ids` | دالة |
| `جروثبوك_ريموت_سافيد_جراوبس_ويث_ريموت_جمّع_يدس` | `growthbook.remote_saved_groups.with_remote_group_ids` | دالة |
| `جروثبوك_كوديجين_بيثون_نوع_فور` | `growthbook.codegen.python_type_for` | دالة |
| `جروثبوك_كوديجين_جينيرات` | `growthbook.codegen.generate` | دالة |
| `جروثبوك_كوديجين_ديكريبت_بيلود` | `growthbook.codegen.decrypt_payload` | دالة |
| `جروثبوك_كوديجين_مين` | `growthbook.codegen.main` | دالة |
| `جروثبوك_كوديجين_يكستراكت_فيتور_أنواع` | `growthbook.codegen.extract_feature_types` | دالة |
| `جروثبوك_كوديجين_ينفير_فيتور_نوع` | `growthbook.codegen.infer_feature_type` | دالة |
| `جروثبوك_كور_باديد_فيرسيون_نص` | `growthbook.core.paddedVersionString` | دالة |
| `جروثبوك_كور_برون_شرط` | `growthbook.core.pruneCondition` | دالة |
| `جروثبوك_كور_تشوس_فارياتيون` | `growthbook.core.chooseVariation` | دالة |
| `جروثبوك_كور_جبهاش` | `growthbook.core.gbhash` | دالة |
| `جروثبوك_كور_جلب_بوكيت_رانجيس` | `growthbook.core.getBucketRanges` | دالة |
| `جروثبوك_كور_جلب_كويري_نص_وفيريد` | `growthbook.core.getQueryStringOverride` | دالة |
| `جروثبوك_كور_جلب_مسار` | `growthbook.core.getPath` | دالة |
| `جروثبوك_كور_جلب_نوع` | `growthbook.core.getType` | دالة |
| `جروثبوك_كور_جلب_يكوال_ويغتس` | `growthbook.core.getEqualWeights` | دالة |
| `جروثبوك_كور_ريدوك_بيلود` | `growthbook.core.reduce_payload` | دالة |
| `جروثبوك_كور_شغّل_يكسبيريمينت` | `growthbook.core.run_experiment` | دالة |
| `جروثبوك_كور_فنف_1_ا_32` | `growthbook.core.fnv1a32` | دالة |
| `جروثبوك_كور_كومبار` | `growthbook.core.compare` | دالة |
| `جروثبوك_كور_هل_وبيراتور_وبجيكت` | `growthbook.core.isOperatorObject` | دالة |
| `جروثبوك_كور_هل_ين` | `growthbook.core.isIn` | دالة |
| `جروثبوك_كور_هل_ين_كل` | `growthbook.core.isInAll` | دالة |
| `جروثبوك_كور_يفال_اند` | `growthbook.core.evalAnd` | دالة |
| `جروثبوك_كور_يفال_بريريقس` | `growthbook.core.eval_prereqs` | دالة |
| `جروثبوك_كور_يفال_شرط` | `growthbook.core.evalCondition` | دالة |
| `جروثبوك_كور_يفال_شرط_قيمة` | `growthbook.core.evalConditionValue` | دالة |
| `جروثبوك_كور_يفال_فيتور` | `growthbook.core.eval_feature` | دالة |
| `جروثبوك_كور_يفال_وبيراتور_شرط` | `growthbook.core.evalOperatorCondition` | دالة |
| `جروثبوك_كور_يفال_ور` | `growthbook.core.evalOr` | دالة |
| `جروثبوك_كور_يليم_طابق` | `growthbook.core.elemMatch` | دالة |
| `جروثبوك_كور_ين_مدى` | `growthbook.core.inRange` | دالة |
| `جروثبوك_كور_ين_ناميسباك` | `growthbook.core.inNamespace` | دالة |
| `جروثبوك_كومون_أنواع_اسينك_تراكينج_رد_نداء` | `growthbook.common_types.AsyncTrackingCallback` | دالة |
| `جروثبوك_كومون_أنواع_بويلد_ريموت_يفال_بيلود` | `growthbook.common_types.build_remote_eval_payload` | دالة |
| `جروثبوك_كومون_أنواع_بيلود_فيلتيرس` | `growthbook.common_types.PayloadFilters` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_بوفير` | `growthbook.common_types.TrackingBuffer` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_بوفير_امسح` | `growthbook.common_types.TrackingBuffer.clear` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_بوفير_جلب_كالس` | `growthbook.common_types.TrackingBuffer.get_calls` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_بوفير_ريكورد` | `growthbook.common_types.TrackingBuffer.record` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_ديدوب_مفتاح` | `growthbook.common_types.tracking_dedupe_key` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_رد_نداء` | `growthbook.common_types.TrackingCallback` | دالة |
| `جروثبوك_كومون_أنواع_تراكينج_وسير_كونتيكست` | `growthbook.common_types.tracking_user_context` | دالة |
| `جروثبوك_كومون_أنواع_جلوبال_كونتيكست` | `growthbook.common_types.GlobalContext` | دالة |
| `جروثبوك_كومون_أنواع_خيارات` | `growthbook.common_types.Options` | دالة |
| `جروثبوك_كومون_أنواع_ستاك_كونتيكست` | `growthbook.common_types.StackContext` | دالة |
| `جروثبوك_كومون_أنواع_سنابشوت_اتريبوتيس` | `growthbook.common_types.snapshot_attributes` | دالة |
| `جروثبوك_كومون_أنواع_سنابشوت_وسير_كونتيكست` | `growthbook.common_types.snapshot_user_context` | دالة |
| `جروثبوك_كومون_أنواع_صفّي` | `growthbook.common_types.Filter` | دالة |
| `جروثبوك_كومون_أنواع_فارياتيون_ميتا` | `growthbook.common_types.VariationMeta` | دالة |
| `جروثبوك_كومون_أنواع_فاليدات_ريموت_يفال_خيارات` | `growthbook.common_types.validate_remote_eval_options` | دالة |
| `جروثبوك_كومون_أنواع_فيتور` | `growthbook.common_types.Feature` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_إلى_قاموس` | `growthbook.common_types.Feature.to_dict` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_رول` | `growthbook.common_types.FeatureRule` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_رول_إلى_قاموس` | `growthbook.common_types.FeatureRule.to_dict` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_ريفريش_ستراتيجي` | `growthbook.common_types.FeatureRefreshStrategy` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_نتيجة` | `growthbook.common_types.FeatureResult` | دالة |
| `جروثبوك_كومون_أنواع_فيتور_نتيجة_إلى_قاموس` | `growthbook.common_types.FeatureResult.to_dict` | دالة |
| `جروثبوك_كومون_أنواع_فيتوريس_إلى_ديكتس` | `growthbook.common_types.features_to_dicts` | دالة |
| `جروثبوك_كومون_أنواع_فيتوريس_فروم_قاموس` | `growthbook.common_types.features_from_dict` | دالة |
| `جروثبوك_كومون_أنواع_كونتيكستوال_بانديت_اسيجنمينت` | `growthbook.common_types.ContextualBanditAssignment` | دالة |
| `جروثبوك_كومون_أنواع_كونتيكستوال_بانديت_ديفينيتيون` | `growthbook.common_types.ContextualBanditDefinition` | دالة |
| `جروثبوك_كومون_أنواع_كونتيكستوال_بانديت_كونتيكست` | `growthbook.common_types.ContextualBanditContext` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_اسينك_ستيكي_بوكيت_سيرفيك` | `growthbook.common_types.AbstractAsyncStickyBucketService` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_اسينك_ستيكي_بوكيت_سيرفيك_جلب_اسيجنمينتس` | `growthbook.common_types.AbstractAsyncStickyBucketService.get_assignments` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_اسينك_ستيكي_بوكيت_سيرفيك_جلب_كل_اسيجنمينتس` | `growthbook.common_types.AbstractAsyncStickyBucketService.get_all_assignments` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_اسينك_ستيكي_بوكيت_سيرفيك_جلب_مفتاح` | `growthbook.common_types.AbstractAsyncStickyBucketService.get_key` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_اسينك_ستيكي_بوكيت_سيرفيك_ساف_اسيجنمينتس` | `growthbook.common_types.AbstractAsyncStickyBucketService.save_assignments` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_ستيكي_بوكيت_سيرفيك` | `growthbook.common_types.AbstractStickyBucketService` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_ستيكي_بوكيت_سيرفيك_جلب_اسيجنمينتس` | `growthbook.common_types.AbstractStickyBucketService.get_assignments` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_ستيكي_بوكيت_سيرفيك_جلب_كل_اسيجنمينتس` | `growthbook.common_types.AbstractStickyBucketService.get_all_assignments` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_ستيكي_بوكيت_سيرفيك_جلب_مفتاح` | `growthbook.common_types.AbstractStickyBucketService.get_key` | دالة |
| `جروثبوك_كومون_أنواع_مجرد_ستيكي_بوكيت_سيرفيك_ساف_اسيجنمينتس` | `growthbook.common_types.AbstractStickyBucketService.save_assignments` | دالة |
| `جروثبوك_كومون_أنواع_نتيجة` | `growthbook.common_types.Result` | دالة |
| `جروثبوك_كومون_أنواع_نتيجة_إلى_قاموس` | `growthbook.common_types.Result.to_dict` | دالة |
| `جروثبوك_كومون_أنواع_هل_كلاود_هوست` | `growthbook.common_types.is_cloud_host` | دالة |
| `جروثبوك_كومون_أنواع_وسير_كونتيكست` | `growthbook.common_types.UserContext` | دالة |
| `جروثبوك_كومون_أنواع_يفالواتيون_كونتيكست` | `growthbook.common_types.EvaluationContext` | دالة |
| `جروثبوك_كومون_أنواع_يكسبيريمينت` | `growthbook.common_types.Experiment` | دالة |
| `جروثبوك_كومون_أنواع_يكسبيريمينت_إلى_قاموس` | `growthbook.common_types.Experiment.to_dict` | دالة |
| `جروثبوك_كومون_أنواع_يكسبيريمينت_حدّث` | `growthbook.common_types.Experiment.update` | دالة |
| `جروثبوك_بلوجينس_أساس_TYPE_تشيكينج` | `growthbook.plugins.base.TYPE_CHECKING` | ثابت |
| `جروثبوك_بلوجينس_جروثبوك_تراكينج_TYPE_تشيكينج` | `growthbook.plugins.growthbook_tracking.TYPE_CHECKING` | ثابت |
| `جروثبوك_بلوجينس_ريكويست_كونتيكست_TYPE_تشيكينج` | `growthbook.plugins.request_context.TYPE_CHECKING` | ثابت |
| `جروثبوك_جروثبوك_TYPE_تشيكينج` | `growthbook.growthbook.TYPE_CHECKING` | ثابت |
| `جروثبوك_جروثبوك_ريموت_GROUP_IDS_اتريبوت` | `growthbook.growthbook.REMOTE_GROUP_IDS_ATTRIBUTE` | ثابت |
| `جروثبوك_جروثبوك_كلينت_TYPE_تشيكينج` | `growthbook.growthbook_client.TYPE_CHECKING` | ثابت |
| `جروثبوك_ريموت_سافيد_جراوبس_ريموت_GROUP_IDS_اتريبوت` | `growthbook.remote_saved_groups.REMOTE_GROUP_IDS_ATTRIBUTE` | ثابت |
| `جروثبوك_كور_ريموت_GROUP_IDS_اتريبوت` | `growthbook.core.REMOTE_GROUP_IDS_ATTRIBUTE` | ثابت |
| `جروثبوك_كور_كونتيكستوال_بانديت_فالباك_LEAF_ID` | `growthbook.core.CONTEXTUAL_BANDIT_FALLBACK_LEAF_ID` | ثابت |
| `جروثبوك_كور_ويغت_SUM_MAX` | `growthbook.core.WEIGHT_SUM_MAX` | ثابت |
| `جروثبوك_كور_ويغت_SUM_MIN` | `growthbook.core.WEIGHT_SUM_MIN` | ثابت |
| `جروثبوك_كومون_أنواع_TYPE_تشيكينج` | `growthbook.common_types.TYPE_CHECKING` | ثابت |
