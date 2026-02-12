# راهنمای کامل پیدا کردن لینک RTSP دوربین‌ مداربسته


	

					
				راهنمای کامل پیدا کردن لینک RTSP دوربین‌ مداربسته					
													
								Estimated reading: 1 minute							
														
								88 views							
												
								
			
		
			
			
				
اگر می‌خواهید تصویر زنده دوربین مداربسته خود را روی کامپیوتر، موبایل یا نرم‌افزار مدیریت ویدیو (VMS) ببینید، اولین چیزی که لازم دارید لینک RTSP است.RTSP یا Real Time Streaming Protocol یک پروتکل استاندارد برای پخش ویدیو از دوربین‌های تحت شبکه (IP Camera) است. مشکل اینجاست که پیدا کردن این لینک همیشه ساده نیست، مخصوصاً اگر دفترچه راهنمای دوربین یا اطلاعات کافی در دسترس نباشد.



در این مقاله به‌صورت گام‌به‌گام روش‌های پیدا کردن لینک RTSP را بررسی می‌کنیم: از استفاده از فرمت‌های عمومی برندها گرفته تا کشف خودکار با نرم‌افزارهای هوشمند.







چرا لینک RTSP مهم است؟



لینک RTSP مثل یک آدرس دقیق برای دسترسی به تصویر زنده دوربین شماست. با داشتن آن می‌توانید:




تصویر زنده ببینید: در پلیرهایی مثل VLC بدون نیاز به نرم‌افزار اختصاصی.



ویدیو ضبط کنید: مستقیم روی سیستم یا سرور خود.



مدیریت متمرکز داشته باشید: چندین دوربین از برندهای مختلف را در یک نرم‌افزار VMS مثل Blue Iris یا ZoneMinder جمع کنید.



از راه دور وصل شوید: (در صورت تنظیم درست شبکه و پورت فورواردینگ).








روش‌های پیدا کردن لینک RTSP



۱. استفاده از فرمت استاندارد برند (ساده‌ترین روش)



بیشتر برندهای معتبر یک الگوی مشخص برای لینک RTSP دارند. ساختار کلی معمولاً این است:



rtsp://&#91;username]:&#91;password]@&#91;IP_Address]:&#91;Port]/&#91;Path]




username → نام کاربری (معمولاً admin)



password → رمز عبور دوربین



IP_Address → آدرس آی‌پی (مثلاً 192.168.1.100)



Port → پورت RTSP (اغلب 554)



Path → مسیر استریم (وابسته به برند و مدل دوربین)




📌 نمونه فرمت RTSP برندهای رایج:



برندفرمت RTSPنکات مهمHikvisionrtsp://user:pass@IP:554/Streaming/Channels/101101 برای استریم اصلی، 102 برای فرعیDahua / Amcrestrtsp://user:pass@IP:554/cam/realmonitor?channel=1&amp;subtype=0channel=1، subtype=0 اصلی، subtype=1 فرعیAxisrtsp://user:pass@IP:554/axis-media/media.ampنیاز به فعال‌سازی در وب‌اینترفیسTP-Linkrtsp://user:pass@IP:554/stream1stream1 اصلی، stream2 فرعیFoscamrtsp://user:pass@IP:554/videoMainvideoMain اصلی، videoSub فرعیReolinkrtsp://user:pass@IP:554/h264Preview_01_main01 کانال اصلیVivotekrtsp://user:pass@IP:554/live.sdpگاهی live/1.sdpHanwha (Samsung)rtsp://user:pass@IP:554/profile1/media.smpprofile1 یا profile2Sonyrtsp://user:pass@IP:554/mediamp4بسته به مدل متفاوت است



🔑 نکته: همیشه مستندات مدل دقیق دوربین را چک کنید، چون مسیر (Path) می‌تواند تغییر کند.







۲. بررسی رابط کاربری وب دوربین



اگر به پنل وب دوربین دسترسی دارید:




IP دوربین را پیدا کنید (با ابزارهایی مثل CCTV Camera Finder یا از طریق مودم).



وارد  رابط کاربری وب شوید (IP را در مرورگر بزنید و با یوزر/پسورد لاگین کنید).



بخش تنظیمات Stream/RTSP را پیدا کنید. معمولاً لینک آماده یا حداقل مسیر و پورت را در بخش شبکه دوربین نشان می‌دهد.



در برخی مدل‌ها باید گزینه فعال‌سازی RTSP را روشن کنید، ولی معمولا این گزینه بصورت پیش فرض فعال است.








۳. استفاده از نرم‌افزارهای تخصصی (روش هوشمند)



اگر روش‌های بالا جواب نداد یا دوربین شما برند ناشناخته بود، ابزارهای کشف خودکار بهترین راه هستند.



معرفی نرم‌افزار CCTV Camera Finder



این نرم‌افزار متن‌باز روی GitHub موجود است و به طور خودکار دوربین‌های شبکه را اسکن کرده و لینک RTSP را پیشنهاد می‌دهد.



ویژگی‌ها:




اسکن خودکار شبکه و نمایش IP دوربین‌ها



تشخیص برند و مدل



تولید لینک RTSP مطابق پایگاه داده برندها



پشتیبانی از برندهای متنوع



رایگان و متن‌باز




چگونه استفاده کنیم؟




CCTV Camera Finder را از GitHub دانلود کنید



فایل اجرایی را اجرا کنید (نصب خاصی لازم نیست).



محدوده IP را اسکن کنید.



دوربین‌ها و لینک پیشنهادی RTSP نمایش داده می‌شود.



یوزر/پسورد واقعی خود را جایگزین کنید.



لینک را در VLC یا نرم‌افزار VMS تست کنید.








نکات امنیتی مهم




یوزر و پسورد پیش‌فرض را فوراً تغییر دهید.



دسترسی RTSP را محدود کنید و فقط به افراد مجاز بدهید.



Firmware دوربین را به‌روز نگه دارید.



در پورت‌فورواردینگ دقت کنید. اگر قصد دسترسی از بیرون دارید، حتماً از رمز قوی یا VPN استفاده کنید.








جمع‌بندی



پیدا کردن لینک RTSP همیشه ساده نیست، اما با دانستن الگوهای برندها، بررسی وب‌اینترفیس و در نهایت استفاده از نرم‌افزارهایی مثل CCTV Camera Finder می‌توانید خیلی سریع به نتیجه برسید.



اگر به تصویر زنده دسترسی پیدا کردید، یادتان باشد امنیت را فدای راحتی نکنید. رمز قوی، محدودسازی دسترسی و به‌روزرسانی مداوم کلید محافظت از دوربین‌های شماست.
			

            		

		
	
	    
		            
                
                
					                        
                            
                                
								Still stuck?                                
									How can we help?                                
                            
                        
						
    
    
        
            
                
            
            
                 How can we help? 
	                        
            
                
                    
                        <input type="text" class="form-control" value="" name="name"
                            id="name" placeholder="Name" required>
                    
                    
                        <input type="email" class="form-control" value=""
                               name="email" id="email" placeholder="Email"
                             required>
                    
                    
                        <input type="text" class="form-control" name="subject" id="subject"
                            placeholder="Subject" required>
                    
                    
                        <textarea name="message" id="massage"
                            placeholder="Message" required>
                    
                    
                        
                        
                            Send                        
                    
                    
                        
                    
                
            
        
    
                        
                            
								Was this page helpful?                                
                                    <a href="#" class="h_btn positive" data-id="3451" data-type="positive"
                                       title="No votes yet">
                                        Yes                                    
                                    <a href="#" class="h_btn negative red" data-id="3451" data-type="negative"
                                       title="No votes yet">
                                        No                                    
                                
                            
                        
					                
            
		    


---
🔗 **منبع اصلی مقاله:**

👉 [https://intellsoft.ir/docs/cctv-camera-timelapse-software-guide/complete-guide-to-finding-the-rtsp-link-of-a-cctv-camera/](https://intellsoft.ir/docs/cctv-camera-timelapse-software-guide/complete-guide-to-finding-the-rtsp-link-of-a-cctv-camera/?utm_source=github_wiki&utm_medium=wiki&utm_campaign=timelapse_docs)
