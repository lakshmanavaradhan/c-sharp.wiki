//solution to create dns cache

using System;
using System.Collections;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Net;
using System.IO;
namespace ConsoleApplication1
{
    class Program
    {
        public static void Main(string[] args)
        {
            IPAddress ip_Address;
            long system_Time;
            if (File.Exists("C:\\Users\\vicky\\Desktop\\out.txt"))
            {
                //string read_IP = File.ReadAllText("C:\\Users\\Shwetha\\Desktop\\out.txt");
                Console.WriteLine("File Exists");
                //Console.Read();
                string[] read_Lines = File.ReadAllLines("C:\\Users\\Shwetha\\Desktop\\out.txt");
                //var c_time = lines[1]; //to read paticluar line from file
                long timeFromCache = Convert.ToInt64(read_Lines[1]);
                Console.WriteLine("CacheCreateTime: " + timeFromCache);
                long set_TTL = timeFromCache + 10000;
                Console.WriteLine("TTL: " + set_TTL);
                system_Time = DateTime.Now.Ticks / TimeSpan.TicksPerMillisecond;
                
                Console.WriteLine("CurrSysTime: " + system_Time);
                if (system_Time > set_TTL)
                {
                    String domain_Name = "www.google.com";
                    ip_Address = Dns.GetHostAddresses(domain_Name)[0];
                    system_Time = DateTime.Now.Ticks / TimeSpan.TicksPerMillisecond;
                    Console.WriteLine("ttl expried");
                    Console.WriteLine("file reloaded");
                    Console.WriteLine("reassigning  IP: " + ip_Address);
                    using (StreamWriter writer = new StreamWriter("C:\\Users\\vicky\\Desktop\\out.txt"))
                    {
                        Console.SetOut(writer);
                        Console.WriteLine(ip_Address);
                        Console.WriteLine(system_Time);
                    }
                }
                else
                {
                    string[] Read_line = File.ReadAllLines("C:\\Users\\Shwetha\\Desktop\\out.txt");
                    //var ip = lines1[0]; //to read paticluar line from file
                    IPAddress U_IP = IPAddress.Parse(Read_line[0]);
                    Console.WriteLine("IP using: " + U_IP);
                }
            }
            else
            {
                String domain_name = "www.google.com";
                ip_Address = Dns.GetHostAddresses(domain_name)[0];
                system_Time = DateTime.Now.Ticks / TimeSpan.TicksPerMillisecond;
                System.Console.Write("First :File Is Created");
                using (StreamWriter writer = new StreamWriter("C:\\Users\\vicky\\Desktop\\out.txt"))
                {
                    Console.SetOut(writer);
                    Console.WriteLine(ip_Address);
                    Console.WriteLine(system_Time);


                }
            }
            Console.Read();
        }
    }
}


